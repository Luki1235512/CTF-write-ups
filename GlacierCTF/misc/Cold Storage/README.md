# [Cold Storage](https://play.glacierctf.com/challenges#Cold%20Storage-17)

Ice VII is pretty cool.

## Step 1: Extract and read the source

Work in a fresh, empty directory.

```bash
tar xzf cold-storage.tar.gz
cd cold-storage
find . -type f
```

```
./cold-storage/Dockerfile
./cold-storage/flag.txt
./cold-storage/deploy.sh
./cold-storage/package.json
./cold-storage/entrypoint.sh
./cold-storage/src/archive.js
./cold-storage/src/record-crypto.js
./cold-storage/src/server.js
./cold-storage/src/public/index.html
```

```bash
cat entrypoint.sh
```

```sh
#!/bin/sh
export FLAG="$(cat /flag.txt)"
exec node --random-seed=1337 /app/server.js
```

Two things to note. The flag is in an environment variable, not reachable by path traversal, so the intended path is the `/api/open` logic. The `--random-seed=1337` only fixes V8's `Math.random`, which seeds the archive timestamps and sample values, not the AES key. The key comes from `randomBytes(16)`, which is a real CSPRNG and differs on every instance. We never need the key.

## Step 2: Understand the record format and the nonce

```bash
cat src/record-crypto.js
```

The record encoding is fixed-width and fully predictable:

```js
function encodeRecord({ classification, sample }) {
  return Buffer.from(`${classification.padEnd(10)}|${sample.padEnd(21)}`);
}
```

So the plaintext is always `classification` padded to 10 bytes, a `|`, then `sample` padded to 21 bytes. That is exactly 32 bytes, which is two AES blocks with no partial block and no AAD. Important for the math later: block 1 is bytes 0 to 15, block 2 is bytes 16 to 31.

The nonce is derived from the timestamp only:

```js
function createNonce(recorded) {
  return createHash("sha256")
    .update(Temporal.Instant.from(recorded).epochNanoseconds.toString())
    .digest()
    .subarray(0, 12);
}
```

Same timestamp instant means same nonce. The key never changes during a run, so same instant means same `(key, nonce)` pair, which is the GCM failure condition.

## Step 3: Read the server endpoints

```bash
cat src/server.js
```

The relevant pieces:

```js
function isTimestamp(value) {
  return (
    typeof value === "string" && /^\d{4}-\d\d-\d\dT\d\d:\d\d:\d\dZ$/.test(value)
  );
}
```

```js
function handleImport(request, response) {
  const { recorded, sample } = request.body;
  if (importUsed) {
    /* 409 */
  }
  if (
    !isTimestamp(recorded) ||
    typeof sample !== "string" ||
    !/^[a-z0-9-]{2,21}$/.test(sample)
  ) {
    /* 400 */
  }
  if (archive.some((record) => record.recorded === recorded)) {
    /* 409, already exists */
  }
  const record = { classification: "open", sample };
  encryptedFields = encryptRecord(key, recorded, record);
  importUsed = true;
  return sendForm(response, 200, { recorded, ...record, ...encryptedFields });
}
```

```js
function handleOpen(request, response) {
  const { recorded, ciphertext, tag } = request.body;
  // validates hex lengths, then:
  record = decryptRecord(key, recorded, ciphertext, tag);   // throws on bad tag -> 403
  const isTarget = record.classification === 'restricted'
    && record.sample === 'Ice-VII';
  if (record.classification !== 'open' && !isTarget) { /* 403 */ }
  // ...
  ...(isTarget ? { flag: process.env.FLAG } : {})
}
```

Three facts fall out of this:

1. `/api/import` is single use (`importUsed`). It always sets `classification` to `open` and lets us pick `sample`, but `sample` is restricted to `[a-z0-9-]`, so we cannot import `Ice-VII` directly (capital letters are rejected). We must forge the restricted record ourselves.
2. The import rejects a `recorded` that string-equals an existing archive record. It compares strings, not instants. That is the hole.
3. The `isTimestamp` regex validates seconds as `\d\d`, so `60` passes the format check even though a clock never shows `:60`.

The target plaintext we need `/api/open` to decrypt is therefore:

```
"restricted" + "|" + "Ice-VII" padded to 21  ==  b"restricted|Ice-VII              "
```

`restricted` is already 10 characters, so `padEnd(10)` leaves it unchanged, which makes the forged plaintext line up to a clean 32 bytes.

## Step 4: Confirm the datetime quirk

The archive timestamps come from `new Date(...).toISOString()` in `src/archive.js`, so they always have real seconds in `00` to `59`. The import accepts `:60`. The question is what `Temporal.Instant.from` does with a leap second. Confirm it rather than assume it. The server runs Node 26 where `Temporal` is a global; locally use the polyfill, which follows the same spec.

```bash
mkdir /tmp/temporal && cd /tmp/temporal
npm init -y >/dev/null 2>&1
npm install @js-temporal/polyfill >/dev/null 2>&1
cat > t.mjs << 'EOF'
import { Temporal } from '@js-temporal/polyfill';
const ns = s => { try { return Temporal.Instant.from(s).epochNanoseconds.toString(); }
                  catch (e) { return 'ERR:' + e.message.slice(0,40); } };
for (const t of [
  '1972-12-31T23:59:59Z',
  '1972-12-31T23:59:60Z',   // leap-second variant of the line above
  '1994-05-28T12:34:60Z',   // :60 clamps to :59
  '1994-05-27T24:00:00Z',   // hour 24 end-of-day
  '1994-05-28T12:60:00Z',   // minute 60
]) console.log(t, '->', ns(t));
EOF
node t.mjs
```

```
1972-12-31T23:59:59Z -> 94694399000000000
1972-12-31T23:59:60Z -> 94694399000000000
1994-05-28T12:34:60Z -> 770128499000000000
1994-05-27T24:00:00Z -> ERR:value out of range: 0 <= 24 <= 23
1994-05-28T12:60:00Z -> ERR:value out of range: 0 <= 60 <= 59
```

Only one aliasing survives the regex: seconds `60` parses to the same instant as seconds `59`. Hour `24` and minute `60` are rejected by Temporal, so they are dead ends. That means we need an archive record whose timestamp ends in `:59Z`. Its `:60Z` twin is a different string (so it passes the uniqueness check) that resolves to the same nonce.

## Step 5: The nonce-reuse forgery math

Pick the archive record `R` whose timestamp ends `:59Z`. We know everything about it from `/archive`:

- `recorded`, which gives the nonce indirectly.
- `sample`, so the plaintext is `P_R = encode("open", sample)`, fully known.
- `ciphertext` `C_R` and `tag` `T_R`.

Now call `/api/import` once with the `:60Z` twin timestamp and a sample we choose. To keep the algebra trivial, choose the import sample to be `R`'s sample with only its last character changed. Both samples start with `ice-` and share all but the last byte, so:

- Classification is `open` in both, same first block.
- The changed byte sits in the second block (byte position 16 to 31 of the buffer).

The result: the two plaintexts, and therefore the two ciphertexts, differ only in block 2. Define

```
dC1 = C_R[0:16]  XOR  C_imp[0:16]   = 0        (block 1 identical)
dC2 = C_R[16:32] XOR  C_imp[16:32]  != 0
dT  = T_R        XOR  T_imp
```

For a two-block message GHASH is `C1 * H^3 XOR C2 * H^2 XOR len * H`. With the same nonce the `S` term and the `len` term cancel in `dT`, and with `dC1 = 0` the `H^3` term drops out:

```
dT = dC2 * H^2
```

So `H^2 = dT * dC2^-1` and `H = sqrt(H^2)`. In GF(2^128), squaring is linear (Frobenius) and `a^(2^128) = a`, so the square root is `a^(2^127)`. That is a single closed-form value, no root search and no ambiguity. Then recover the per-nonce constant:

```
S = T_R XOR GHASH_H(C_R)
```

Self-check it against the import pair: `GHASH_H(C_imp) XOR S` must equal `T_imp`. If it does, `H` and `S` are correct.

Forge the target. The keystream is the same for this nonce, so recover it from the known archive pair and re-key it to the target plaintext:

```
KS  = P_R XOR C_R
C_t = encode("restricted", "Ice-VII") XOR KS
T_t = GHASH_H(C_t) XOR S
```

Send `recorded` (the original `:59Z` string, which yields the same nonce), `C_t`, and `T_t` to `/api/open`. The tag validates, the record decrypts to `restricted | Ice-VII`, and the flag is returned.

## Step 6: The solver

Pure Python standard library. The GCM tag forgery only needs GF(2^128) arithmetic and XOR, so no AES and no third-party crypto package. Save this as `solve_cold_storage.py`.

```python
#!/usr/bin/env python3
# datetime: Temporal.Instant.from("HH:MM:60Z") clamps the leap second to :59,
#   so ":60Z" and ":59Z" share one AES-128-GCM nonce = sha256(epochNanos)[:12].
#   isTimestamp's regex accepts ":60" and the string-equality "already exists"
#   check is bypassed.
# crypto: /archive gives a valid (ct,tag) at a ":59Z" record with known plaintext.
#   /api/import (once) at the ":60Z" twin gives a 2nd (ct,tag) under the SAME nonce.
#   Pick the import sample so only block2 differs -> dC1=0 -> dT = dC2*H^2 ->
#   H = sqrt(dT*dC2^-1), S = tag_R ^ GHASH_H(C_R).
# web: forge ct+tag for "restricted|Ice-VII" and POST /api/open -> flag.
# Usage: python3 solve_cold_storage.py https://<instance>.cold-storage.web.glacierctf.com
import sys, os, urllib.request, urllib.parse

R=0xE1000000000000000000000000000000
ONE=0x80000000000000000000000000000000
def b2i(b): return int.from_bytes(b,'big')
def i2b(x): return x.to_bytes(16,'big')
def gf_mul(x,y):
    z=0; v=x
    for i in range(127,-1,-1):
        if (y>>i)&1: z^=v
        v=(v>>1)^R if (v&1) else v>>1
    return z
def gf_pow(x,e):
    r=ONE; b=x
    while e:
        if e&1: r=gf_mul(r,b)
        b=gf_mul(b,b); e>>=1
    return r
def gf_inv(x): return gf_pow(x,(1<<128)-2)
def gf_sqrt(x): return gf_pow(x,1<<127)
def ghash_C(H,C):
    y=0
    for i in range(0,len(C),16): y=gf_mul(y^b2i(C[i:i+16]),H)
    return gf_mul(y^(len(C)*8),H)
def encode(cls,smp): return (cls.ljust(10)+'|'+smp.ljust(21)).encode()

def http(base,path,data=None):
    if data is None:
        req=urllib.request.Request(base+path)
    else:
        req=urllib.request.Request(base+path,data=urllib.parse.urlencode(data).encode(),
            headers={'Content-Type':'application/x-www-form-urlencoded'})
    try:
        with urllib.request.urlopen(req,timeout=30) as r: return r.status,r.read().decode()
    except urllib.error.HTTPError as e: return e.code,e.read().decode()

def get_archive(base):
    import time
    for _ in range(15):
        try:
            st,body=http(base,'/archive')
            pairs=urllib.parse.parse_qsl(body,keep_blank_values=True)
            if any(k=='recorded' for k,_ in pairs): return pairs
        except Exception:
            pass
        print("[.] waiting for instance to boot ...",flush=True); time.sleep(4)
    return None

def main():
    base=sys.argv[1].rstrip('/')
    pairs=get_archive(base)
    if pairs is None: print("[!] could not fetch /archive (instance not up?)"); return
    recs=[]; cur=None
    for k,v in pairs:
        if k=='recorded': cur={'recorded':v}; recs.append(cur)
        elif cur is not None: cur[k]=v
    print(f"[*] archive: {len(recs)} records; seconds present:",sorted({r['recorded'][17:19] for r in recs}))
    r59=next((r for r in recs if r['recorded'].endswith(':59Z')),None)
    if not r59:
        print("[!] no ':59Z' record -> leap-second twin unavailable."); return
    ts=r59['recorded']; leap=ts[:17]+'60Z'
    Pa=encode('open',r59['sample']); Ca=bytes.fromhex(r59['ciphertext']); Ta=bytes.fromhex(r59['tag'])
    print(f"[*] archive ts {ts}  sample={r59['sample']!r}")
    our_sample=r59['sample'][:-1]+('0' if r59['sample'][-1]!='0' else '1')
    print(f"[*] import  ts {leap} sample={our_sample!r} (same nonce via leap clamp)")
    import time
    im={}
    for _ in range(6):
        try:
            st,ib=http(base,'/api/import',{'recorded':leap,'sample':our_sample})
            im=dict(urllib.parse.parse_qsl(ib,keep_blank_values=True))
            if 'ciphertext' in im: break
        except Exception as e: ib=str(e)
        time.sleep(2)
    if 'ciphertext' not in im: print(f"[!] import failed: {ib}"); return
    Cb=bytes.fromhex(im['ciphertext']); Tb=bytes.fromhex(im['tag'])
    # block1 identical (only last sample char changed) -> dC1=0 -> dT = dC2*H^2
    dC1=b2i(Ca[:16])^b2i(Cb[:16]); dC2=b2i(Ca[16:])^b2i(Cb[16:]); dT=b2i(Ta)^b2i(Tb)
    if dC1!=0: print("[!] block1 differs (dC1!=0); unexpected"); return
    H=gf_sqrt(gf_mul(dT,gf_inv(dC2)))
    S=b2i(Ta)^ghash_C(H,Ca)
    if (ghash_C(H,Cb)^S)!=b2i(Tb): print("[!] H self-check failed"); return
    print(f"[+] recovered GHASH key H={H:032x}  (self-check OK)")
    Pt=encode('restricted','Ice-VII'); KS=bytes(x^y for x,y in zip(Pa,Ca))
    Ct=bytes(x^y for x,y in zip(Pt,KS)); Tt=i2b(ghash_C(H,Ct)^S)
    print(f"[*] forged ct ={Ct.hex()}")
    print(f"[*] forged tag={Tt.hex()}")
    st,ob=http(base,'/api/open',{'recorded':ts,'ciphertext':Ct.hex(),'tag':Tt.hex()})
    res=dict(urllib.parse.parse_qsl(ob,keep_blank_values=True))
    print(f"[*] /api/open -> {st}")
    if 'flag' in res: print("\n[+] FLAG:",res['flag'])
    else: print("[!] no flag:",ob)

if __name__=='__main__': main()
```

## Step 7: Spawn an instance and run it

Open the launcher and press ENTER to get a per-instance URL. Keep this connection open; closing it or letting the 600 second timer expire kills the instance.

```bash
nc challs.glacierctf.com 13379
```

```bash
Press [ENTER] to start a new instance

[+] https://1e308620d8459da87d1bd8d83f661ef2.cold-storage.web.glacierctf.com
[+] Wait some time until the challenge is fully booted up
[+] You have 600 seconds to solve it
```

Give it a few seconds to boot, then point the solver at that URL:

```bash
python3 solve_cold_storage.py https://1e308620d8459da87d1bd8d83f661ef2.cold-storage.web.glacierctf.com
```

```bash
[*] archive: 32 records; seconds present: ['00', '02', '03', '04', '05', '06', '07', '12', '15', '22', '24', '29', '30', '32', '33', '35', '36', '39', '40', '41', '42', '43', '46', '48', '56', '59']
[*] archive ts 1972-12-31T23:59:59Z  sample='ice-e1512db7'
[*] import  ts 1972-12-31T23:59:60Z sample='ice-e1512db0' (same nonce via leap clamp)
[+] recovered GHASH key H=56c0e5e746191205696860d467173bde  (self-check OK)
[*] forged ct =0fe89020a061b0db100382eb1a04f2b9a16413ee383ffe87eb5e71cea3e597b6
[*] forged tag=1e028f527abf9ebf30c05d3e5519d0a5
[*] /api/open -> 200

[+] FLAG: gctf{*}
```

The `:59Z` record that the archive provides is `1972-12-31T23:59:59Z`, which is an actual historical leap-second boundary. The self-check passing confirms `H` and `S` are right before anything is sent to `/api/open`, and the forged tag validates on the first try.
