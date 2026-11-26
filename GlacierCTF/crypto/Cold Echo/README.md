# [Cold Echo](https://play.glacierctf.com/challenges#Cold%20Echo-24)

We lost the reactor's calibration profile after the cold-start test. The test readings and the receipt are still there. Can you recover the profile that was signed?

## Step 1: Extract the archive and check integrity

```bash
tar xzf cold-echo.tar.gz
cd cold-echo
find . -type f
```

```
./README.md
./archive.json
./sha256sum
```

```bash
sha256sum -c sha256sum
```

```
./README.md: OK
./archive.json: OK
```

## Step 2: Read the spec and the data

```bash
cat README.md
cat archive.json
```

The facts that matter from `README.md`:

- `P` has exact degree `degree` (42) over `GF(prime)` with `prime = 17179869143`, and `P(1) = 1`.
- Each `trace` pair `[u, reading]` is `reading = P(u) * P(u^-1) mod prime`.
- `forward` is `[t, reading]` with `reading = P(t)`. Here `t = 89`.
- `receipt_der_b64` is a DER ECDSA signature (P-256, SHA-256) under `public_key_pem`.
- The signed message is ASCII, LF line endings, trailing LF on the last line:

```text
GLACIER-COLD-ECHO-v1
<batch>
<prime> <degree>
<one "u reading" line per trace pair, in file order>
<t> <forward reading>
<c0> <c1> ... <c42>
```

- Flag body is `base64(flag_mask_b64) XOR SHA256(b"cold-echo-flag-pad-v1\n" + message)`, encoded URL-safe Base64 without padding, wrapped in `gctf{...}`.

Everything in the message except the last line is already in `archive.json`. The only unknown is the coefficient line, so the whole challenge is recovering `P`.

## Step 3: Turn the trace into a polynomial in s = u + 1/u

Write `P(X) = c * prod (X - r_i)`. Then

```
P(u) * P(1/u) = c^2 * prod (u - r_i)(1/u - r_i)
```

Each factor `(u - r)(1/u - r) = 1 - r(u + 1/u) + r^2 = 1 + r^2 - r*s`, which depends on `u` only through `s = u + 1/u`. So `R(u) = T(s)` with `T` of degree 42 in `s`.

Interpolation points:

- 42 points `(s_i, reading_i)` with `s_i = u_i + u_i^-1 mod p`.
- `u = 1` gives `s = 2` and `T(2) = P(1)^2 = 1`. This is the 43rd point, which is why the normalization `P(1) = 1` is given.

43 distinct `s` values determine the degree-42 `T` uniquely (the solver asserts they are distinct).

## Step 4: Rebuild Q and factor it

Multiply `T(X + 1/X)` by `X^42` to clear denominators:

```
Q(X) = sum_k T_k * (X^2 + 1)^k * X^(42 - k)
```

Since `(X - r)(1/X - r) * X = (X - r)(1 - rX)`, `Q(X)` is `P(X)` times `X^42 * P(1/X)` up to a constant, so `Q` has degree 84 and its roots are the roots of `P` together with their inverses.

Factoring `Q` over `GF(p)` (FLINT does this in well under a second) gives 84 distinct linear factors. Group the roots into 42 pairs `{r, r^-1}`. None of the roots is `+1` or `-1`, so every pair has two distinct members and there is no forced root.

`P` contains exactly one member of each pair. Swapping `r` for `1/r` leaves `P(u)P(1/u)` unchanged, so the trace gives no information about which member is the real root. That leaves 2^42 candidates.

## Step 5: Use the forward reading (meet in the middle)

Brute-forcing 2^42 polynomials is too slow (a naive loop over the choices did not finish in two minutes and would take far longer). Use the forward reading instead. With `P(1) = 1`, for a chosen root set `{rho_i}`:

```
P(t) = P(t) / P(1) = prod_i (t - rho_i) / (1 - rho_i)
```

Define `h(r) = (t - r) / (1 - r)`. Start from the choice "first member of every pair" and let `w_i = h(b_i) / h(a_i)` be the multiplier for swapping pair `i` to its second member. Then we need

```
prod_{i in S} w_i = forward_reading / prod_i h(a_i)
```

for some subset `S` of the 42 pairs. That is a subset-product problem in `GF(p)*`. Split the pairs into two halves of 21, enumerate the 2^21 products of each half, store the first half in a dictionary, and for each second-half product look up `target / product`. This takes a few seconds.

One equation in a group of size about 2^34 cuts 2^42 candidates down to about 2^8. The search found 243 candidates, consistent with that estimate.

## Step 6: Pick the signed candidate with the ECDSA receipt

For each of the 243 candidates, multiply out `P`, scale it so `P(1) = 1`, write all 43 coefficients in ascending order (least nonnegative residues, decimal), build the message from Step 2, and call ECDSA verify with the given public key. Exactly one candidate verifies. Its message is then hashed with the pad prefix and XORed with the mask.

## Step 7: The solver

Save this as `solve_cold_echo.py`:

```python
#!/usr/bin/env python3
# Cold Echo (GlacierCTF) solver.
# trace gives R(u) = P(u)P(1/u), a polynomial T in s = u + 1/u of degree d.
# Interpolate T, rebuild Q(X) = X^d T(X + 1/X) = P(X) * P*(X), factor over F_p.
# Roots come in pairs {r, 1/r}; P takes one root from each pair.
# forward reading P(t) (with P(1) = 1) is a subset-product constraint, solved by
# meet-in-the-middle. The ECDSA receipt picks the one signed candidate.
# Usage: python3 -I solve_cold_echo.py path/to/archive.json
import json, sys, base64, hashlib
from flint import nmod_poly
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ec

A = json.load(open(sys.argv[1]))
p, d = A["prime"], A["degree"]
trace = A["trace"]
t, fr = A["forward"]

# 1. Interpolate T(s) from d+1 points: the d trace points plus s=2 (u=1), T(2)=P(1)^2=1
xs = [2] + [(u + pow(u, -1, p)) % p for u, _ in trace]
ys = [1] + [r for _, r in trace]
assert len(set(xs)) == d + 1
T = nmod_poly([0], p)
for i in range(d + 1):
    num = nmod_poly([1], p); den = 1
    for j in range(d + 1):
        if i != j:
            num *= nmod_poly([-xs[j] % p, 1], p)
            den = den * (xs[i] - xs[j]) % p
    T += num * (ys[i] * pow(den, -1, p) % p)
tc = [int(c) for c in T.coeffs()] + [0] * (d + 1)

# 2. Q(X) = sum tc[k] (X^2+1)^k X^(d-k), degree 2d
X = nmod_poly([0, 1], p); X2p1 = nmod_poly([1, 0, 1], p)
Q = nmod_poly([0], p)
for k in range(d + 1):
    Q += tc[k] * X2p1 ** k * X ** (d - k)
print("[*] deg Q =", Q.degree())

# 3. Factor and pair the roots
_, facs = Q.factor()
print("[*] factor degrees:", sorted({f.degree() for f, _ in facs}),
      "multiplicities:", sorted({e for _, e in facs}))
roots = []
for f, e in facs:
    assert f.degree() == 1 and e == 1
    c = [int(x) for x in f.coeffs()]
    roots.append(-c[0] * pow(c[1], -1, p) % p)
pairs, seen = [], set()
for r in roots:
    if r in seen: continue
    ri = pow(r, -1, p)
    assert ri in roots and ri != r
    seen |= {r, ri}
    pairs.append((r, ri))
n = len(pairs)
print("[*] root pairs:", n)

# 4. P(t)/P(1) = prod over chosen roots of (t - rho)/(1 - rho). Meet in the middle.
h = lambda r: (t - r) * pow(1 - r, -1, p) % p
base, w = 1, []
for a, b in pairs:
    base = base * h(a) % p
    w.append(h(b) * pow(h(a), -1, p) % p)   # factor for swapping a -> b
target = fr * pow(base, -1, p) % p
m = n // 2
def enum(ws):
    L = [1]
    for x in ws: L = L + [v * x % p for v in L]
    return L
L1, L2 = enum(w[:m]), enum(w[m:])
D = {}
for i, v in enumerate(L1): D.setdefault(v, []).append(i)
sols = []
for j, v in enumerate(L2):
    for i in D.get(target * pow(v, -1, p) % p, []):
        sols.append(i | (j << m))
print("[*] candidates matching forward reading:", len(sols))

# 5. Build each receipt message and verify the ECDSA signature
pub = serialization.load_pem_public_key(A["public_key_pem"].encode())
sig = base64.b64decode(A["receipt_der_b64"])
mask = base64.b64decode(A["flag_mask_b64"])
for s in sols:
    P = nmod_poly([1], p)
    for k, (a, b) in enumerate(pairs):
        P *= nmod_poly([-(b if s >> k & 1 else a) % p, 1], p)
    P *= pow(int(P(1)), -1, p)
    assert int(P(t)) == fr
    co = [int(c) for c in P.coeffs()]
    co += [0] * (d + 1 - len(co))
    lines = ["GLACIER-COLD-ECHO-v1", A["batch"], f"{p} {d}"]
    lines += [f"{u} {r}" for u, r in trace]
    lines += [f"{t} {fr}", " ".join(map(str, co))]
    msg = ("\n".join(lines) + "\n").encode()
    try:
        pub.verify(sig, msg, ec.ECDSA(hashes.SHA256()))
    except Exception:
        continue
    pad = hashlib.sha256(b"cold-echo-flag-pad-v1\n" + msg).digest()
    body = bytes(x ^ y for x, y in zip(mask, pad))
    print("[+] signature verifies for candidate", hex(s))
    print("[+] coefficients:", co)
    print("[+] FLAG: gctf{" + base64.urlsafe_b64encode(body).rstrip(b"=").decode() + "}")
```

## Step 8: Run it

```bash
python3 -I solve_cold_echo.py archive.json
```

```
[*] deg Q = 84
[*] factor degrees: [1] multiplicities: [1]
[*] root pairs: 42
[*] candidates matching forward reading: 243
[+] signature verifies for candidate 0x197a7816bfd
[+] coefficients: [11782335728, 15050702239, 3797047751, 7416381152, 5392461169, 11440482748, 2699918251, 1860647332, 8585001886, 15233453359, 12825134468, 10524570811, 9732538306, 5769389048, 11978964307, 12244245405, 13561421955, 11331292902, 10077157791, 3964581133, 14103796659, 11183421998, 12142137977, 13791458538, 2360805652, 7170225858, 5096156679, 5461905604, 13206392550, 472211876, 14967010902, 4413590058, 12982602456, 3366622070, 6305620312, 3842456724, 12112514060, 15080738822, 10504485684, 13156436705, 14265067822, 7957263947, 5926339596]
[+] FLAG: gctf{*}
```

Total runtime was about 8 seconds. The signature check is what proves the result: of the 243 polynomials that fit every reading, only this one produces the message the controller signed.

## Why the readings do not hide the profile

- The trace readings `P(u)P(1/u)` lose exactly one bit per root (which of `r` or `1/r`), and nothing else. They pin `P` down to 2^42 choices, which sounds large but has structure.
- A single forward reading is a multiplicative equation over those choices, and multiplicative subset problems split cleanly in half, so meet in the middle beats brute force by a factor of 2^21.
- The signature over the full coefficient list acts as a public checksum on `P`. Once the candidate set is a few hundred, testing each one against it is trivial.
