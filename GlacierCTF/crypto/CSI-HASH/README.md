# [CSI-HASH](https://play.glacierctf.com/challenges#CSI-HASH-16)

Everyone fears about quantum-computers breaking public-key primitives but no one thinks about hash functions.
To fix this gap we introduce the isogenie based hash function CSI-HASH.

## 1. Extract the handout

```bash
tar xzf csi-hash.tar.gz
cd csi_hash
ls
```

Output:

```
challenge.sage  deploy.bat  deploy.sh  docker-compose.yml  Dockerfile  entrypoint.sh  flag.txt  sha256sum
```

`challenge.sage` is the only interesting file. The Dockerfile just preparses it with SageMath 10.6 and serves it with socat.

## 2. Read the source

```bash
cat challenge.sage
```

The relevant parts:

```python
PRIMES = [3, 5, 7, 11, ..., 127, 131, 179]     # 32 small odd primes
BLOCK_SIZE = len(PRIMES)                        # 32

self.p = 4 * prod(self.primes) - 1

def process_block(self, intermediate_hash, message_block):
    E = self.montgomery_curve(intermediate_hash, self.p)   # y^2 = x^3 + A x^2 + x
    es = [item for item in message_block][:]               # bytes become exponents
    while any(es):
        ...  # standard CSIDH loop: apply l_i-isogenies e_i times
    return self.montgomery_coefficient(E)                  # hash = Montgomery A

def main():
    challenge_msg = "".join(random.choices(string.ascii_letters, k=BLOCK_SIZE))
    print(f"Here is your challenge: {challenge_msg}")
    message = input("> ")
    if challenge_msg == message:
        print("Hey, don't cheat!"); exit(1)
    if hash.digest(challenge_msg.encode()) == hash.digest(message.encode()):
        print(flag)
```

Observations:

- The hash is the CSIDH group action. Byte `i` of the message is the exponent `e_i` for prime `l_i`, starting from the curve with `A = 0` (`y^2 = x^3 + x`). The output is the Montgomery coefficient `A` of the final curve.
- The challenge is 32 characters, exactly one block, so no padding is added.
- Only one block works anyway. In `digest`, the loop `while i < len(blocks)` never increments `i`, so any input longer than 32 bytes hangs. The answer must be exactly 32 single-byte characters.
- We need a different 32 byte message that maps to the same curve.

## 3. Vulnerability

The CSIDH action of an exponent vector `(e_1, ..., e_32)` is the action of the ideal class `[l_1^e_1 * ... * l_32^e_32]` with `l_i = (l_i, pi - 1)`. Two messages collide when their exponent vectors differ by a vector that acts trivially.

Here `p + 1 = 4 * prod(l_i)`, so `pi - 1` lies in every `l_i`, and `prod(l_i)` is the principal ideal `((pi - 1)/2)` in the maximal order. CSIDH acts through `Z[pi]`, and for `p = 3 mod 8` the class number of `Z[pi]` is 3 times that of the maximal order. So `[prod(l_i)]` lies in the kernel of the map to the maximal order's class group, which has order 3, which gives:

```
[prod(l_i)]^3 = 1
```

The all-3 vector `(3, 3, ..., 3)` therefore acts trivially, and for any 32 byte message `m`:

```
H(m) = H(m + (3, 3, ..., 3))
```

In practice: add 3 to every character of the challenge. The challenge uses only `ascii_letters`, so the shifted characters are at most `'z' + 3 = '}'`. They stay printable ASCII and single-byte after `.encode()`.

You can confirm `p mod 8`:

```python
from math import prod
P=[3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97,101,103,107,109,113,127,131,179]
p=4*prod(P)-1; print(p.bit_length(), p % 8)"
```

Output:

```
177 3
```

## 4. Verify the collision locally (optional)

Sage is not needed. This is a plain Python x-only CSIDH implementation (Montgomery ladder plus Velu/Costello-Hisil odd-degree isogenies) that computes the same action as `process_block`:

```python
import random, sys
from math import prod
P=[3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97,101,103,107,109,113,127,131,179]
p=4*prod(P)-1
inv=lambda a:pow(a,p-2,p)
def issq(a): return pow(a,(p-1)//2,p)!=p-1
def xDBL(X,Z,A24p,C24):
    t0=(X-Z)%p;t1=(X+Z)%p;t0=t0*t0%p;t1=t1*t1%p
    Z2=C24*t0%p;X2=Z2*t1%p;t1=(t1-t0)%p;t0=A24p*t1%p;Z2=(Z2+t0)%p;Z2=Z2*t1%p
    return X2,Z2
def xADD(XP,ZP,XQ,ZQ,XD,ZD):
    t0=(XP+ZP)%p;t1=(XP-ZP)%p;t2=(XQ-ZQ)%p;t3=(XQ+ZQ)%p
    t0=t0*t2%p;t1=t1*t3%p;t2=(t0+t1)%p;t3=(t0-t1)%p
    return ZD*t2*t2%p, XD*t3*t3%p
def ladder(k,X,Z,A):
    A24p=(A+2)%p;C24=4
    if k==0: return (1,0)
    R0=(X,Z);R1=xDBL(X,Z,A24p,C24)
    for b in bin(k)[3:]:
        if b=='1': R0=xADD(*R0,*R1,X,Z);R1=xDBL(*R1,A24p,C24)
        else: R1=xADD(*R0,*R1,X,Z);R0=xDBL(*R0,A24p,C24)
    return R0
def isog(A,KX,KZ,l,pts):
    A24p=(A+2)%p;C24=4
    Ks=[(KX,KZ)]
    if l>3: Ks.append(xDBL(KX,KZ,A24p,C24))
    for i in range(2,(l-1)//2):
        Ks.append(xADD(*Ks[-1],KX,KZ,*Ks[-2]))
    out=[]
    for (X,Z) in pts:
        t0=1;t1=1
        for (Xi,Zi) in Ks:
            a=(X-Z)*(Xi+Zi)%p;b=(X+Z)*(Xi-Zi)%p
            t0=t0*(a+b)%p;t1=t1*(b-a)%p
        out.append((X*t0*t0%p, Z*t1*t1%p))
    a=(A+2)%p;d=(A-2)%p
    pa=1;pd=1
    for (Xi,Zi) in Ks:
        pa=pa*(Xi-Zi)%p;pd=pd*(Xi+Zi)%p
    a2=pow(a,l,p)*pow(pd,8,p)%p;d2=pow(d,l,p)*pow(pa,8,p)%p
    An=2*(a2+d2)*inv((a2-d2)%p)%p
    return An,out
def act(A,es):
    es=list(es)
    while any(es):
        x=random.randrange(p);rhs=(x*x*x+A*x*x+x)%p
        s=1 if issq(rhs) else -1
        S=[i for i,e in enumerate(es) if e!=0 and (e>0)==(s>0)]
        if not S: continue
        k=prod(P[i] for i in S)
        X,Z=ladder(4*prod(P)//k,x,1,A)
        for i in reversed(S):
            l=P[i]
            KX,KZ=ladder(k//l,X,Z,A)
            if KZ%p==0: continue
            if s>0:
                A2,(Q,)=isog(A,KX,KZ,l,[(X,Z)])
            else:
                A2n,(Q,)=isog((-A)%p,(-KX)%p,KZ,l,[((-X)%p,Z)]);A2=(-A2n)%p;Q=((-Q[0])%p,Q[1])
            A=A2;X,Z=Q;es[i]-=s;k//=l
    return A
if __name__=="__main__":
    print(act(0,list(sys.argv[1].encode())))
```

Check that the all-3 vector is the smallest uniform shift that acts trivially:

```python
from csidh import act
for k in (1,2,3): print(k, act(0,[k]*32))"
```

Output:

```
1 6
2 188270939500840731196151103351923464818418726348041533
3 0
```

Shifts of 1 and 2 move the curve. A shift of 3 lands back on `A = 0`.

Check the collision on a challenge string:

```bash
python3 csidh.py ElUFzyKIQznKpTLFmEtcJoinmFspuMKE
python3 csidh.py 'HoXI}|NLT}qNsWOIpHwfMrlqpIvsxPNH'
```

Both commands print the same `A` value.

## 5. Get the challenge from the live service

```bash
nc challs.glacierctf.com 13378
```

Output:

```
Welcome to CSI-HASH
I bet you aren't able to find a preimage!
Here is your challenge: ElUFzyKIQznKpTLFmEtcJoinmFspuMKE
>
```

The challenge is random on every connection. Leave this connection open.

## 6. Compute the second preimage

In a second terminal, shift every character of the challenge by 3:

```bash
python3 -c "print(''.join(chr(ord(c)+3) for c in 'ElUFzyKIQznKpTLFmEtcJoinmFspuMKE'))"
```

Output:

```
HoXI}|NLT}qNsWOIpHwfMrlqpIvsxPNH
```

## 7. Send it and read the flag

Paste the shifted string at the `>` prompt in the open `nc` session:

```
> HoXI}|NLT}qNsWOIpHwfMrlqpIvsxPNH
Let me compute the hashes ... this might take some time
Wow, you fund a preimage?
Here, take this: gctf{ac0dbddb0eea3de5c7a04695487358a8c3034abf1758c4c9be95233476351cb0}
```

The server takes a while because it computes two CSIDH actions in Sage. Don't close the connection before the flag prints.

To do steps 5 to 7 in one command:

```python
import socket
s = socket.create_connection(("challs.glacierctf.com", 13378))
buf = b""
while b"challenge: " not in buf or not buf.endswith(b"> "):
    buf += s.recv(4096)
chal = buf.split(b"challenge: ")[1].split(b"\n")[0].decode().strip()
s.sendall(("".join(chr(ord(c) + 3) for c in chal) + "\n").encode())
out = b""
while True:
    d = s.recv(4096)
    if not d:
        break
    out += d
print(out.decode())
EOF
```

Output ends with:

```
Here, take this: gctf{*}
```
