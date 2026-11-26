# [Decipher Stage 2](https://play.glacierctf.com/challenges#Decipher%20Stage%202-5)

Welcome to the Decipher, our state-of-the-art flag encryption tool with integrated exectution proofs.
For increased performance, we no longer wrap the key.

Files are identical to stage 1.

## Step 1: Extract, verify, and understand the S-box structure

```bash
tar xzf decipher-2.tar.gz
cd decipher-2
find . -type f
sha256sum -c sha256sum
python3 -m pip install numpy cryptography
```

All files report `OK`.

From Stage 1 we know the S-box has a 6-dimensional linear-structure space V. That gives a decomposition:

- Pick two masks `y1, y2` orthogonal to every element of V. Then `q(x) = (<y1,x>, <y2,x>)` is a linear map to 2 bits that is 0 on V.
- `S(x) = N[q(x)] ^ M(x)`, where `M` is linear over GF(2) and `N` is a 4-entry table. The solver builds `M` and `N` and asserts the decomposition holds for all 256 inputs.

So once you know `q` of an S-box input, the S-box is an affine function of its input.

The attack:

1. Run the Stage 1 equivalent-key walk. Equivalent keys differ from the real ones by elements of V, and `q` is 0 on V, so `q(state ^ rk)` from the equivalent walk equals `q` for the real cipher. That gives `q` for all 160 data-path S-box inputs of encryption 0.
2. Encrypt plaintext 0 symbolically. Each state bit is a GF(2) affine form in the 128 unknown key bits. Every data-path S-box adds 2 linear equations (its `q` must match the known value), and its output stays affine.
3. The key schedule SubWord has 4 S-boxes per round whose `q` is not leaked. A DFS guesses only the `q` bits the current equations do not already fix. Wrong guesses quickly give a contradiction (0 = 1) in Gaussian elimination and get pruned.
4. At the end, require `state(10) ^ rk10 == C0` (128 more equations). The surviving branch fixes all 128 key bits.

## Step 2: Recover the real key and decrypt the flag

Save this as `solve2.py`:

```python
import sys
from functools import reduce
from hashlib import sha256
import numpy as np
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

sys.path.insert(0, sys.argv[1])
from decipher import DeCipher, SBOX, RCON

S = SBOX
u8 = lambda a: bytes(np.asarray(a).astype(np.uint8))
par = lambda x: bin(x).count("1") & 1

# ---- 1. Decompose the S-box: S(x) = N[q(x)] ^ M(x) ----
V = [a for a in range(256) if len({S[x ^ a] ^ S[x] for x in range(256)}) == 1]
assert len(V) == 64                       # 6-dim linear-structure space (incl. 0)
duals = [y for y in range(1, 256) if all(par(y & a) == 0 for a in V)]
y1, y2 = duals[0], duals[1]               # q = (<y1,x>, <y2,x>) vanishes on V
q = lambda x: par(x & y1) | (par(x & y2) << 1)
w1 = next(w for w in range(256) if q(w) == 1)
w2 = next(w for w in range(256) if q(w) == 2)
cV = {a: S[a] ^ S[0] for a in V}          # linear on V


def M(x):                                 # linear map, equal to cV on V, 0 on w1, w2
    t = q(x)
    return cV[x ^ (w1 if t & 1 else 0) ^ (w2 if t & 2 else 0)]


N = {}
for x in range(256):
    N.setdefault(q(x), set()).add(S[x] ^ M(x))
assert all(len(v) == 1 for v in N.values())
N = {k: v.pop() for k, v in N.items()}
Mcol = [M(1 << j) for j in range(8)]

# ---- 2. GF(2) symbolic bytes: each bit is an int, bits 0..127 = key bits, bit 128 = constant ----
ONE = 1 << 128
cbyte = lambda c: [ONE if c >> i & 1 else 0 for i in range(8)]
bxor = lambda a, b: [x ^ y for x, y in zip(a, b)]


def Mapply(sb):
    out = [0] * 8
    for j in range(8):
        for i in range(8):
            if Mcol[j] >> i & 1:
                out[i] ^= sb[j]
    return out


def qforms(sb):
    return [reduce(lambda a, i: a ^ (sb[i] if y >> i & 1 else 0), range(8), 0) for y in (y1, y2)]


sbox_sym = lambda sb, qv: bxor(Mapply(sb), cbyte(N[qv]))   # affine once q is fixed


def xtime(sb):
    o = [0] + sb[:7]
    for i in (0, 1, 3, 4):                # reduction by 0x11b
        o[i] ^= sb[7]
    return o


def mix_columns(st):
    st = list(st)
    for c in range(4):
        v = st[4 * c:4 * c + 4]
        for k in range(4):
            a0, a1, a2, a3 = v[k], v[(k + 1) % 4], v[(k + 2) % 4], v[(k + 3) % 4]
            st[4 * c + k] = bxor(bxor(xtime(a0), bxor(xtime(a1), a1)), bxor(a2, a3))
    return st


def shift_rows(b):
    b = list(b)
    b[1], b[5], b[9], b[13] = b[5], b[9], b[13], b[1]
    b[2], b[6], b[10], b[14] = b[10], b[14], b[2], b[6]
    b[3], b[7], b[11], b[15] = b[15], b[3], b[7], b[11]
    return b


class LinSys:                             # incremental Gaussian elimination over GF(2)
    def __init__(self, rows=None):
        self.rows = dict(rows or {})

    def reduce(self, f):
        while True:
            m = f & (ONE - 1)
            if not m:
                return f
            p = m.bit_length() - 1
            if p not in self.rows:
                return f
            f ^= self.rows[p]

    def add(self, f):                     # add equation f == 0, False on contradiction
        f = self.reduce(f)
        if f == 0:
            return True
        if f == ONE:
            return False
        p = (f & (ONE - 1)).bit_length() - 1
        for k in self.rows:
            if self.rows[k] >> p & 1:
                self.rows[k] ^= f
        self.rows[p] = f
        return True

    def value(self, f):
        f = self.reduce(f)
        return None if f & (ONE - 1) else f >> 128


# ---- 3. Equivalent-key walk (stage 1 method) to learn q of every data-path S-box input ----
def data_path_q(P, proofs):
    def one_round(s, k):
        s = bytearray(S[a ^ b] for a, b in zip(s, k))
        DeCipher.shift_rows(s)
        DeCipher.mix_columns(s)
        return s
    states = [bytearray(p) for p in P]
    Q = []
    for r in range(10):
        diffs = []
        for i in range(1, 16):
            dd = bytearray(u8(proofs[0, i, r + 1]))
            DeCipher.mix_columns_inv(dd)
            DeCipher.shift_rows_inv(dd)
            diffs.append(dd)
        k = bytearray(16)
        for b in range(16):
            k[b] = next(x for x in range(256)
                        if all(S[states[0][b] ^ x] ^ S[states[i][b] ^ x] == diffs[i - 1][b]
                               for i in range(1, 16)))
        Q.append([q(states[0][b] ^ k[b]) for b in range(16)])
        states = [one_round(s, k) for s in states]
    return Q


# ---- 4. Symbolic encryption of P0 under the unknown real key, DFS over key-schedule q bits ----
def recover(P0, C0, Q):
    sols = []

    def dfs(r, sysm, rk, st):
        x = [bxor(st[b], rk[b]) for b in range(16)]
        for b in range(16):                       # data-path q values are known
            f1, f2 = qforms(x[b])
            if not sysm.add(f1 ^ (ONE if Q[r][b] & 1 else 0)):
                return
            if not sysm.add(f2 ^ (ONE if Q[r][b] & 2 else 0)):
                return
        nst = mix_columns(shift_rows([sbox_sym(x[b], Q[r][b]) for b in range(16)]))
        w = [rk[12 + (i + 1) % 4] for i in range(4)]   # RotWord of last key word
        qf = [qforms(b) for b in w]
        unknown = [(i, j) for i in range(4) for j in range(2) if sysm.value(qf[i][j]) is None]
        for g in range(1 << len(unknown)):            # guess only undetermined q bits
            s2 = LinSys(sysm.rows)
            if not all(s2.add(qf[i][j] ^ (ONE if g >> t & 1 else 0))
                       for t, (i, j) in enumerate(unknown)):
                continue
            qs = [s2.value(qf[i][0]) | (s2.value(qf[i][1]) << 1) for i in range(4)]
            tw = [sbox_sym(w[i], qs[i]) for i in range(4)]
            tw[0] = bxor(tw[0], cbyte(RCON[r]))
            nrk = list(rk)
            for c in range(4):
                for i in range(4):
                    nrk[4 * c + i] = bxor(rk[4 * c + i], tw[i] if c == 0 else nrk[4 * (c - 1) + i])
            if r < 9:
                dfs(r + 1, s2, nrk, nst)
                continue
            s3 = LinSys(s2.rows)                       # final whitening must give C0
            if all(s3.add(bxor(nst[b], nrk[b])[i] ^ (ONE if C0[b] >> i & 1 else 0))
                   for b in range(16) for i in range(8)):
                sols.append(s3)

    key = [[1 << (8 * b + i) for i in range(8)] for b in range(16)]
    dfs(0, LinSys(), key, [cbyte(c) for c in P0])
    out = []
    for s in sols:
        bits = [s.value(1 << k) for k in range(128)]
        if None not in bits:
            out.append(bytes(sum(bits[8 * b + i] << i for i in range(8)) for b in range(16)))
    return out


d = np.load(sys.argv[1] + "/output_stage2.npz")
P = [u8(p) for p in d["plaintexts"]]
C = [u8(c) for c in d["ciphertexts"]]
Q = data_path_q(P, d["proofs"])
for key in recover(P[0], C[0], Q):
    cipher = DeCipher(key)
    if all(cipher.encrypt(p) == c for p, c in zip(P, C)):
        print("base key", key.hex())
        gcm_key = sha256(cipher._round_keys).digest()
        print(AESGCM(gcm_key).decrypt(b"\0" * 12, u8(d["flag"]), None).decode())
```

Run it:

```bash
time python3 -I solve2.py decipher-2
```

```
base key 2f3762f3f277d89957613a661802dd5c
gctf{*}

real    0m47.768s
```

The run takes around 50 seconds. The recovered base key reproduces all 16 known plaintext and ciphertext pairs, and the AES-GCM tag verifies under `sha256` of its round keys. The same script was also checked against a locally generated random key, which it recovered exactly.
