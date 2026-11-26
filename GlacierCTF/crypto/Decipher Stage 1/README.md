# [Decipher Stage 1](https://play.glacierctf.com/challenges#Decipher%20Stage%201-4)

Welcome to the Decipher, our state-of-the-art flag encryption tool with integrated exectution proofs.

## Step 1: Extract, verify and check the S-box

```bash
tar xzf decipher-1.tar.gz
cd decipher-1
find . -type f
sha256sum -c sha256sum
```

All files report `OK`.

Now test the S-box for linear structures, meaning nonzero `a` where `S(x ^ a) ^ S(x)` is the same for every `x`:

```python
import sys;
sys.path.insert(0, "decipher-1")
from decipher import SBOX as S
ls = [a for a in range(1, 256) if len({S[x ^ a] ^ S[x] for x in range(256)}) == 1]
print("linear structures:", len(ls))
```

```
linear structures: 63
```

63 nonzero values plus 0 form a 6-dimensional subspace V. For any key byte `k` and any `v` in V, `S(x ^ k ^ v) = S(x ^ k) ^ c(v)` with `c(v)` a constant. So only the coset `k + V` (2 bits out of 8) affects the nonlinear part. Replacing `k` with another member of its coset just adds a constant to the S-box output, the same for every encryption.

Why that matters with the proofs: undoing MixColumns and ShiftRows (both linear) on `proofs[0, i, r+1]` gives the S-box output difference `S(s0 ^ k) ^ S(si ^ k)` for every byte of round r. We know the round 0 states (the plaintexts), so we can brute-force each key byte against 15 differences. That leaves exactly 64 candidates per byte, one coset. Pick any of them, compute the round 1 states for all 16 encryptions, and repeat. The constant error from picking the "wrong" coset member gets absorbed into the next round's key choice, so the pairwise differences always stay correct. After round 9, the last round key is just `C0 ^ state0(10)`.

## Step 2: Build the equivalent cipher and decrypt the flag

Save this as `solve1.py`:

```python
import sys
import numpy as np
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

sys.path.insert(0, sys.argv[1])
from decipher import DeCipher, SBOX

d = np.load(sys.argv[1] + "output_stage1.npz")
u8 = lambda a: bytes(np.asarray(a).astype(np.uint8))
P = [u8(p) for p in d["plaintexts"]]
C = [u8(c) for c in d["ciphertexts"]]
proofs = d["proofs"]            # proofs[i, j, r] = state_i(r) ^ state_j(r)


def one_round(s, k):
    s = bytearray(SBOX[a ^ b] for a, b in zip(s, k))
    DeCipher.shift_rows(s)
    DeCipher.mix_columns(s)
    return s


states = [bytearray(p) for p in P]
keys = []
for r in range(10):
    # S-box output differences of round r, from the round r+1 state differences
    diffs = []
    for i in range(1, 16):
        dd = bytearray(u8(proofs[0, i, r + 1]))
        DeCipher.mix_columns_inv(dd)
        DeCipher.shift_rows_inv(dd)
        diffs.append(dd)
    k = bytearray(16)
    for b in range(16):
        cands = [x for x in range(256)
                 if all(SBOX[states[0][b] ^ x] ^ SBOX[states[i][b] ^ x] == diffs[i - 1][b]
                        for i in range(1, 16))]
        assert len(cands) == 64     # one coset of the linear-structure space
        k[b] = cands[0]             # any member is an equivalent key byte
    keys.append(k)
    states = [one_round(s, k) for s in states]

last = bytes(a ^ b for a, b in zip(states[0], C[0]))
for s, c in zip(states, C):
    assert bytes(a ^ b for a, b in zip(s, last)) == c
print("equivalent cipher reproduces all 16 ciphertexts")

cipher = DeCipher(bytes(16))
cipher._round_keys = np.array(keys + [bytearray(last)])
flag_key = cipher.decrypt(u8(d["wrapped_key"]))
print("flag key", flag_key.hex())
print(AESGCM(flag_key).decrypt(b"\0" * 12, u8(d["flag"]), None).decode())
```

Run it with the challenge directory as the argument:

```bash
python3 -I solve1.py decipher-1
```

```
equivalent cipher reproduces all 16 ciphertexts
flag key 9f291cd4aced45919deae8677ef88f0f
gctf{*}
```

The equivalent round keys reproduce all 16 known ciphertexts, `decrypt(wrapped_key)` gives the GCM key, and AES-GCM authenticates the ciphertext, so the flag is confirmed by the tag.
