# [Twisted Vigenere](https://play.glacierctf.com/challenges#Twisted%20Vigenere-6)

We all love the Vigenere cipher. But I'm sure you can't get the key if the plaintext is random.

## Step 1: Extract and check the files

```bash
tar xzf twisted-vigenere.tar.gz
cd twisted-vigenere
find . -type f
```

Output:

```
./gen.py
./output.txt
./pyproject.toml
./sha256sum
./uv.lock
```

Check the hashes:

```bash
sha256sum -c sha256sum
```

```
./uv.lock: OK
./gen.py: OK
./pyproject.toml: OK
./output.txt: OK
```

## Step 2: Read the generator

```bash
cat /gen.py
```

The important lines:

```python
vigenere = Vigenere(flag)                 # key = the flag bytes
rnd_ver, _, _ = random.getstate()         # only reads the state, draws nothing
pt = random.randbytes(2536)
ct = vigenere.encrypt(pt)                 # ct[i] = pt[i] ^ flag[i % len(flag)]
```

`output.txt` is `ct` in base64, wrapped at 80 columns.

## How the attack works

`random.randbytes(n)` in CPython takes `n / 4` 32-bit words from MT19937 and writes them little-endian. 2536 / 4 = 634 words. The generator state is 624 words, so the output contains 10 words beyond one full state.

Each MT output is `temper(S[i])`. `temper` is linear over GF(2) and invertible, so `untemper` is a fixed 32x32 bit matrix. Call the untempered words `x[i]`. Two relations hold:

1. For the 10 extra words (i = 0..9):
   `x[i+624] = x[i+397] ^ twist((x[i] & 0x80000000) | (x[i+1] & 0x7fffffff))`
   where `twist(y) = (y >> 1) ^ (0x9908b0df if y & 1 else 0)`.
2. `randbytes` is the first draw after seeding, so word 0 is the start of a twist block. The last word of that block is computed as
   `x[623] = x[396] ^ twist((old_S[623] & 0x80000000) | (x[0] & 0x7fffffff))`.
   `old_S[623]` is unknown, but its top bit only lands in bit 30 of the result, so the other 31 bits are usable equations.
   Every ciphertext word is `ct_word = pt_word ^ key_word`, where `key_word` is 4 key bytes chosen by position. Substituting `pt_word = ct_word ^ key_word` into the relations, everything is linear in the key bits with constants coming from the ciphertext. The unknown random plaintext disappears.

For a key length `L` that gives `8 * L` unknowns and these equations:

- 10 x 32 = 320 from relation 1
- 31 from relation 2
- 48 bits fixing `gctf{` and the closing `}`
- `L` bits forcing every key byte to be ASCII (top bit 0)

Relation 2 is needed. Without it, at `L = 48` key bytes 44 to 46 only appear in output word 407, which would only show up in an equation for word 634, and that word was never generated. Those 3 bytes are then underdetermined. Word 623 covers key bytes 44 to 47 (2492 mod 48 = 44), so relation 2 fixes them.

The key length is unknown, so the script tries every `L` from 6 to 119 and runs Gaussian elimination for each.

## Step 3: Write the solver

Create `solve.py`:

```python
#!/usr/bin/env python3
import base64
import sys

ct = base64.b64decode(open(sys.argv[1]).read())
NWORDS = len(ct) // 4                  # 2536 / 4 = 634 MT outputs
CW = [int.from_bytes(ct[4 * i:4 * i + 4], "little") for i in range(NWORDS)]
MAG = 0x9908B0DF


def temper(y):
    y ^= y >> 11
    y ^= (y << 7) & 0x9D2C5680
    y ^= (y << 15) & 0xEFC60000
    y ^= y >> 18
    return y & 0xFFFFFFFF


# Untemper is linear over GF(2). Invert the 32x32 temper matrix once.
# INV[c] = mask of tempered bits whose XOR gives untempered bit c.
def invert_temper():
    cols = [temper(1 << b) for b in range(32)]
    rows = []
    for r in range(32):
        a = sum(((cols[c] >> r) & 1) << c for c in range(32))
        rows.append([a, 1 << r])
    for c in range(32):
        p = next(i for i in range(c, 32) if rows[i][0] >> c & 1)
        rows[c], rows[p] = rows[p], rows[c]
        for i in range(32):
            if i != c and rows[i][0] >> c & 1:
                rows[i][0] ^= rows[c][0]
                rows[i][1] ^= rows[c][1]
    return [rows[c][1] for c in range(32)]


INV = invert_temper()


def solve(L):
    nv = 8 * L            # unknowns: the bits of the key
    CONST = 1 << nv       # bit used as the constant term of an equation

    # Untempered MT output word i as 32 affine forms in the key bits.
    def word(i):
        tempered = []
        for b in range(32):
            k = (4 * i + b // 8) % L
            m = 1 << (k * 8 + b % 8)
            if CW[i] >> b & 1:
                m ^= CONST
            tempered.append(m)
        out = []
        for c in range(32):
            m = 0
            for r in range(32):
                if INV[c] >> r & 1:
                    m ^= tempered[r]
            out.append(m)
        return out

    # twist input y -> (y >> 1) ^ (MAG if y & 1), on bit vectors
    def twist(y):
        t = y[1:] + [0]
        for k in range(32):
            if MAG >> k & 1:
                t[k] ^= y[0]
        return t

    eqs = []
    # (a) x[i+624] = x[i+397] ^ twist(hi(x[i]) | lo(x[i+1])), i = 0..9
    for i in range(NWORDS - 624):
        a, b, m, n = word(i), word(i + 1), word(i + 397), word(i + 624)
        t = twist(b[:31] + [a[31]])
        eqs += [n[k] ^ m[k] ^ t[k] for k in range(32)]
    # (b) last word of the first twist block:
    #     x[623] = x[396] ^ twist(hi(old S[623]) | lo(x[0]))
    #     The unknown old high bit only lands in bit 30, so skip that bit.
    x0, x396, x623 = word(0), word(396), word(623)
    t = twist(x0[:31] + [0])
    eqs += [x623[k] ^ x396[k] ^ t[k] for k in range(32) if k != 30]
    # (c) flag format: gctf{ ... } and every byte ASCII (top bit 0)
    for j, ch in list(enumerate(b"gctf{")) + [(L - 1, ord("}"))]:
        for b in range(8):
            eqs.append((1 << (j * 8 + b)) | (CONST if ch >> b & 1 else 0))
    for j in range(L):
        eqs.append(1 << (j * 8 + 7))

    # Gaussian elimination
    piv = {}
    for e in eqs:
        x = e
        while x & (CONST - 1):
            h = (x & (CONST - 1)).bit_length() - 1
            if h in piv:
                x ^= piv[h]
            else:
                piv[h] = x
                break
        else:
            if x:                    # 0 = 1, contradiction
                return None, None
    free = nv - len(piv)
    if free:
        return free, None
    sol = 0
    for h in sorted(piv):
        x = piv[h]
        val = (x >> nv) & 1
        val ^= bin(x & (CONST - 1) & ~(1 << h) & sol).count("1") & 1
        if val:
            sol |= 1 << h
    return 0, sol.to_bytes(L, "little")


for L in range(6, 120):
    free, key = solve(L)
    if free is None:
        continue
    if key is None:
        print(f"L={L}: consistent, {free} free bits")
    else:
        print(f"L={L}: unique solution {key}")
```

## Step 4: Run it

```bash
python3 solve.py output.txt
```

Output:

```
L=48: unique solution b'gctf{*}'
L=57: consistent, 10 free bits
L=59: consistent, 24 free bits
...
L=119: consistent, 444 free bits
```

Every `L` below 48 gives a contradiction. `L = 48` is the only length with a unique solution, from 447 equations in 384 unknowns. A wrong length would not satisfy that many independent equations by chance. The longer lengths only stay consistent because they have more unknowns than useful equations.
