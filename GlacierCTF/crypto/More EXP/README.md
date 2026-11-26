# [More EXP](https://play.glacierctf.com/challenges#More%20EXP-11)

FuzzyGmbH built a Encryption Service.
It has not been audited yet, because currently decryption is not supported.

However, one of the interns already raised some concerns.
But he is just the intern, that does he know

## 1. Extract the handout

```bash
tar xzf more_power.tar.gz
cd more_power
ls
```

Output:

```
challenge  deploy.bat  deploy.sh  Dockerfile  entrypoint.sh  flag.txt  requirements.txt  sha256sum
```

`challenge` is a Python script and `requirements.txt` only contains `pycryptodome`.

## 2. Read the source

```bash
cat challenge
```

The relevant parts:

```python
class EncryptionService:
    def __init__(self, bit_size: int=512):
        p = getPrime(bit_size)
        q = getPrime(bit_size)
        self.N = p*q
        ...
    def encrypt(self, e: int, message: int) -> int:
        return pow(message, e, self.N)

service = EncryptionService(2048)       # one N per connection, never printed

while True:
    data = input("> ")
    parsed_data = json.loads(data)
    if "msg" in parsed_data:
        message_to_sign = parsed_data["msg"]
    else:
        message_to_sign = FLAG           # no msg -> encrypts the flag
    exp = int(parsed_data["e"])
    if exp < 0x10001:                    # only lower bound on e
        ...
    if isinstance(message_to_sign, str):
        encrypted_msg = service.encrypt(exp, bytes_to_long(message_to_sign.encode()))
    else:
        encrypted_msg = service.encrypt(exp, message_to_sign)
    print(f"Your encrypted message for {exp}: {hex(encrypted_msg)}")
```

Observations:

- Textbook RSA, no padding.
- N is secret, but it stays the same for the whole connection.
- The user picks `e` freely as long as `e >= 65537`.
- Omitting `msg` encrypts the flag with the chosen `e`.
- `msg` comes from `json.loads`, so it can be any integer, including negative ones.

## 3. Vulnerability

Recovering N. Python's `pow(-1, 65537, N)` returns `N - 1` because 65537 is odd. So sending `msg = -1` gives `c0 = N - 1`, and `N = c0 + 1`.

Common modulus attack. Encrypt the flag twice under the same N with `e1 = 65537` and `e2 = 65538`:

```
c1 = m^65537 mod N
c2 = m^65538 mod N
```

Since `65538 - 65537 = 1`:

```
c2 * c1^(-1) = m^(65538 - 65537) = m  (mod N)
```

The flag is much smaller than the 4096 bit N, so this value is the plaintext directly.

## 4. Write the solver

```python
#!/usr/bin/env python3
# Usage: python3 solve.py <c_neg1_e65537> <c_flag_e65537> <c_flag_e65538>
import sys
c_neg, c1, c2 = (int(x, 16) for x in sys.argv[1:4])
N = c_neg + 1                      # (-1)^65537 mod N = N-1
m = c2 * pow(c1, -1, N) % N        # m^65538 / m^65537 = m
print(m.to_bytes((m.bit_length()+7)//8, 'big').decode())
```

## 5. Test locally

```bash
printf '{"e":65537,"msg":-1}\n{"e":65537}\n{"e":65538}\n\n' | python3 challenge \
  | grep -o 'message for [0-9]*: 0x[0-9a-f]*' | awk '{print $4}' \
  | xargs python3 solve.py
cd ..
```

Output:

```
gctf{FAKE_FAKE_FAKE_FAKE_FAKE_FAKE}
```

The `grep` pattern keeps only the result lines. A plain `grep -o '0x[0-9a-f]*'` also catches the `0x1337` in the welcome banner and the solver then fails with `base is not invertible`.

## 6. Query the live service

All three requests have to go in the same connection, because N is regenerated per connection.

```bash
nc challs.glacierctf.com 13374
```

Send these three lines:

```
{"e": 65537, "msg": -1}
{"e": 65537}
{"e": 65538}
```

The server returns three lines of the form:

```
Your encrypted message for 65537: 0x78133ebdebb7...a8be0f70
Your encrypted message for 65537: 0x1075468e7ca7...462bc4d9e
Your encrypted message for 65538: 0x7591ba114c76...8afdc74f84529
```

(The values are about 1024 hex digits long and different on every connection.)

## 7. Recover the flag

Pass the three hex values to the solver in the order they were received:

```bash
python3 solve.py 0x78133ebd...a8be0f70 0x1075468e...462bc4d9e 0x7591ba11...8afdc74f84529
```

Or do steps 6 and 7 in one command:

```bash
printf '{"e":65537,"msg":-1}\n{"e":65537}\n{"e":65538}\n\n' | nc challs.glacierctf.com 13374 \
  | grep -o 'message for [0-9]*: 0x[0-9a-f]*' | awk '{print $4}' \
  | xargs python3 solve.py
```
