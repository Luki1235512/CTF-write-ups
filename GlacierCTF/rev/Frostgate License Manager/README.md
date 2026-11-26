# [Frostgate License Manager](https://play.glacierctf.com/challenges#Frostgate%20License%20Manager-29)

Our new license manager is unbreakable. Find a valid license key.
(Tested under wine & Windows)

## Step 1: Extract and identify the binary

Unzip directory.

```bash
tar xzf virt.tar.gz
cd virt
find . -type f
```

```
./virt/virt.exe
./virt/sha256sum
```

```bash
file virt.exe
cat sha256sum
sha256sum virt.exe
```

`file` reports `PE32+ executable (console) x86-64 (stripped to external PDB), for MS Windows, 8 sections`. Both hashes are `ec5620b986ee7102054e676998dedcea7e25f101b0def8d7366f83010bf16ce2`.

## Step 2: Look at sections and strings

```bash
objdump -h virt.exe | grep -A1 frost0
```

```
  7 .frost0       000038e4  0000000100029000  0000000100029000  00022200  2**2
                  CONTENTS, CODE, NOREAD
```

A non-standard executable section named `.frost0` is the first hint that there is custom code in there.

```bash
strings -n 6 virt/virt.exe | grep -E 'Frostgate|license|Access|FPC'
```

```
FPC 3.2.3 [2026/02/07] for x86_64 - Win64
%   Frostgate License Manager  v3.1
Enter license key:
 Checking license, please wait...
[+] Access granted. The key you entered is the flag.
[-] Access denied.
```

It is a Free Pascal program. The image base is `0x100000000`, and there are no relocations, so addresses are fixed.

## Step 3: Write two small helpers

`disasm.py` disassembles N instructions from a virtual address.

```python
import sys, pefile, capstone
pe = pefile.PE("virt.exe")
img = pe.get_memory_mapped_image()
B = 0x100000000
md = capstone.Cs(capstone.CS_ARCH_X86, capstone.CS_MODE_64)
addr, n = int(sys.argv[1], 16), int(sys.argv[2])
for ins in md.disasm(img[addr - B:addr - B + n * 15], addr):
    print(hex(ins.address), ins.mnemonic, ins.op_str)
    n -= 1
    if n == 0:
        break
```

`xrefs.py` finds RIP-relative references to the strings. Linear disassembly of the whole `.text` desyncs on padding, so this scans every 4-byte window and checks whether it is a displacement pointing at a target. FPC string constants are referenced through a header that sits just before the text, so the targets are a few bytes before the address where the text starts.

First get the text addresses:

```python
import pefile; pe=pefile.PE('virt.exe'); img=pe.get_memory_mapped_image()
for s in [b'Enter license',b'Access granted',b'Access denied']: print(s, hex(0x100000000+img.find(s)))
```

```
b'Enter license' 0x10001b069
b'Access granted' 0x10001b366
b'Access denied' 0x10001b39e
```

```python
import struct, pefile
pe = pefile.PE("virt.exe")
img = pe.get_memory_mapped_image()
B = 0x100000000
text = pe.sections[0]
s, d = text.VirtualAddress, img[text.VirtualAddress:text.VirtualAddress + text.Misc_VirtualSize]
# FPC string constants: the code points at the header just before the text
targets = {0x10001b068: "Enter license key", 0x10001b360: "Access granted", 0x10001b398: "Access denied"}
for p in range(len(d) - 4):
    t = B + s + p + 4 + struct.unpack_from("<i", d, p)[0]
    if t in targets:
        print(hex(B + s + p - 3), targets[t])
```

```bash
python3 xrefs.py
```

```
0x1000017b8 Enter license key
0x100012551 Access granted
0x100012581 Access denied
0x10001264e Access granted
0x10001267e Access denied
```

There are two separate granted/denied pairs, so there are two checkers. One prompt is in the main program near `0x1000017b8`.

## Step 4: Main program

```bash
python3 disasm.py 0x100001808 18
```

```nasm
0x10000182b call 0x10000f590                    ; ReadLn into the global string
0x100001842 mov rcx, qword ptr [rip + 0x227c7]  ; the key string
0x100001849 call 0x1000121a0                    ; check(key)
```

## Step 5: The dispatcher at 0x1000121a0

```bash
python3 disasm.py 0x1000121a0 23
```

```nasm
0x1000121b8 call 0x100012290        ; copy key (max 0x40 bytes) to global buffer, store length
0x1000121bd lea rbx, [rip + 0x2cc]  ; rbx = 0x100012490
0x1000121c8 call 0x100011fa0        ; f1(key)
0x1000121cd xor rbx, rax
0x1000121d0 call 0x100012100        ; f2()
0x1000121d5 xor rbx, rax
0x1000121dc call 0x1000120b0        ; f3(key)
0x1000121e1 xor rbx, rax
0x1000121e4 mov qword ptr [rbp - 0x10], rbx
```

The rest of the function splits `rbx` into two halves and writes it into an entry of a table at `0x1000190a0`. That table is used later to reach the checker indirectly. The jump target is:

```
target = 0x100012490 ^ f1(key) ^ f2() ^ f3(key)
```

So the real checker at `0x100012490` is only reached when all three helpers return 0.

```bash
python3 disasm.py 0x100011fa0 75
```

f1 is a format check. It sets bit 1 if `len < 7`, bits 2 to 0x20 if any of `g`, `c`, `t`, `f`, `{` is wrong at positions 0 to 4, bit 0x40 if `len < 5`, and bit 0x80 if the last char is not `}`. A well-formed `gctf{...}` key gives 0.

```bash
python3 disasm.py 0x100012100 30
```

f2 is anti-debug (calls into `IsDebuggerPresent` and similar and ORs the results). It returns 0 when no debugger is attached.

```bash
python3 disasm.py 0x1000120b0 20
```

```nasm
0x1000120d6 imul rax, rdx                   ; n*n
0x1000120da add rax, qword ptr [rbp - 0x18] ; + n
0x1000120de and rax, 1
0x1000120e2 movabs rdx, 0x9e3779b97f4a7c15
0x1000120ec imul rax, rdx
```

f3 is `((n*n + n) & 1) * 0x9e3779b97f4a7c15`. `n*n + n = n(n+1)` is always even, so f3 is always 0.

## Step 6: The decoy checker at 0x1000125c0

This is the checker that owns the second granted/denied pair at `0x10001264e`. A clean run (valid format, no debugger) never dispatches here, but its key is easy to read and shows what the author wants you to fall for.

```bash
python3 disasm.py 0x1000125c0 40
```

```nasm
0x1000125d4 cmp dword ptr [rip + 0x13b35], 0x27 ; len == 39
0x1000125fd imul eax, eax, 0x2f
0x100012600 lea eax, [eax + 0xa7]
0x100012607 and eax, 0xff                       ; k = (i*0x2f + 0xa7) & 0xff
0x100012612 lea rdx, [rip + 0x7277]             ; table at 0x100019890
0x10001261d xor ecx, dword ptr [rbp - 0xc]      ; table[i] ^ k must equal key[i]
```

`decoy.py`:

```python
import pefile
img = pefile.PE("virt.exe").get_memory_mapped_image()
t = img[0x19890:0x19890 + 39]          # table at 0x100019890
print(bytes(t[i] ^ ((i * 0x2f + 0xa7) & 0xff) for i in range(39)).decode())
```

```bash
python3 decoy.py
```

```
wrong{f1n4l1z3r_d3c0y_n0t_th3_r34l_0n3}
```

Wrong format and wrong length.

## Step 7: The real checker at 0x100012490

```bash
python3 disasm.py 0x100012490 70
```

```nasm
0x1000124a4 cmp dword ptr [rip + 0x13c65], 0x28 ; len == 40
0x1000124b8 mov eax, dword ptr [rip + 0x13c52]  ; len
0x1000124be xor eax, 0xdeadbeef
0x1000124c3 mov dword ptr [rbp - 8], eax        ; state = len ^ 0xdeadbeef
                                                ; loop i = 0 .. 39
0x1000124e4 movzx ecx, byte ptr [rdx + rax]     ; rcx = key[i]
0x1000124e8 mov r8d, dword ptr [rbp - 4]        ; r8  = i
0x1000124ec mov edx, dword ptr [rbp - 8]        ; rdx = state
0x1000124ef call 0x100012340                    ; r = transform(key[i], state, i)
0x1000124fa lea rdx, [rip + 0x735f]             ; expected table at 0x100019860
0x100012505 xor eax, dword ptr [rbp - 0xc]      ; table[i] ^ r
0x100012508 or eax, dword ptr [rbp - 0x10]      ; accumulate mismatches
0x100012518 movzx edx, byte ptr [rdx + rax]     ; rdx = key[i]
0x10001251c mov r8d, dword ptr [rbp - 4]        ; r8  = i
0x100012520 mov ecx, dword ptr [rbp - 8]        ; rcx = state
0x100012523 call 0x100012410                    ; state = update(state, key[i], i)
0x100012533 cmp dword ptr [rbp - 0x10], 0       ; all matched -> granted
```

In C:

```c
uint32_t state = 40 ^ 0xdeadbeef, bad = (len != 40);
for (int i = 0; i < 40; i++) {
    bad  |= table[i] ^ transform(key[i], state, i);   // table at 0x100019860
    state = update(state, key[i], i);
}
granted = (bad == 0);
```

Each character only depends on the state built from the previous characters, so the key can be recovered one position at a time with at most 95 tries per position.

## Step 8: transform and update are VM stubs

```bash
python3 disasm.py 0x100012340 9
python3 disasm.py 0x100012410 7
```

```nasm
0x100012353 sub rsp, 0x808
0x10001235a push 0            ; bytecode offset
0x10001235f call 0x100029000  ; VM interpreter in .frost0
```

```nasm
0x100012423 sub rsp, 0x808
0x10001242a push 0x241        ; bytecode offset
0x10001242f call 0x100029000
```

Both push a bytecode offset and call the interpreter at `0x100029000`. The bytes after the `call` are bytecode, not x86, which is why the disassembly turns into garbage there. The interpreter itself rewrites its own instructions while running, and those changes stay in memory after the call returns.

Reversing the VM is not needed. The two functions take plain integer arguments in `rcx`, `rdx`, `r8`, return the result in `eax`, and do not read anything else from the program image. That makes them easy to call in an emulator.

## Step 9: Emulate and brute-force with Unicorn

Notes on the setup:

- Map the whole image as RWX, because `.frost0` writes to itself.
- Point GS at a fake TEB whose PEB has `BeingDebugged = 0`, in case the VM touches it.
- Put a `hlt` at a fake return address and push it as the return address, so emulation stops when the function returns.
- Keep one emulator for the whole run and replay the calls in the same order as the binary. Before trying candidates at a position, snapshot `.frost0` and restore it before every try, so the self-modified state matches what the real program would see.

`solve.py`:

```python
import struct, pefile
from unicorn import Uc, UC_ARCH_X86, UC_MODE_64
from unicorn.x86_const import *

pe = pefile.PE("virt.exe")
IMG = bytes(pe.get_memory_mapped_image())
B = 0x100000000
STK, TEB, RET = 0x7000000, 0x6000000, 0x5000000
FROST0 = 0x100029000
TRANSFORM, UPDATE = 0x100012340, 0x100012410

mu = Uc(UC_ARCH_X86, UC_MODE_64)
mu.mem_map(B, ((len(IMG) + 0xfff) & ~0xfff) + 0x10000)  # whole image, RWX (VM rewrites itself)
mu.mem_write(B, IMG)
mu.mem_map(STK, 0x100000)
mu.mem_map(TEB, 0x10000)
mu.mem_map(RET, 0x1000)
mu.mem_write(RET, b"\xf4")                                # hlt = stop address
mu.mem_write(TEB + 0x30, struct.pack("<Q", TEB))          # fake TEB self pointer
mu.mem_write(TEB + 0x60, struct.pack("<Q", TEB + 0x1000)) # fake PEB, BeingDebugged = 0
mu.msr_write(0xC0000101, TEB)                             # GS base

def call(fn, rcx, rdx, r8):
    sp = STK + 0x80000
    mu.mem_write(sp, struct.pack("<Q", RET))
    mu.reg_write(UC_X86_REG_RSP, sp)
    mu.reg_write(UC_X86_REG_RCX, rcx)
    mu.reg_write(UC_X86_REG_RDX, rdx)
    mu.reg_write(UC_X86_REG_R8, r8)
    mu.emu_start(fn, RET, count=50_000_000)
    return mu.reg_read(UC_X86_REG_EAX) & 0xffffffff

table = IMG[0x19860:0x19860 + 40] # expected outputs at 0x100019860
state = 40 ^ 0xdeadbeef           # seed = len(key) ^ 0xdeadbeef
key = b""
for i in range(40):
    snap = bytes(mu.mem_read(FROST0, 0x4000))
    hits = []
    for c in range(0x20, 0x7f):
        mu.mem_write(FROST0, snap)
        if call(TRANSFORM, c, state, i) == table[i]:
            hits.append(c)
    assert len(hits) == 1, (i, bytes(hits))
    c = hits[0]
    mu.mem_write(FROST0, snap)
    call(TRANSFORM, c, state, i)    # replay the real call order
    state = call(UPDATE, state, c, i)
    key += bytes([c])
print(key.decode())
```

```bash
time python3 solve.py
```

The `assert` never fires, so exactly one printable character matches at every position and the key is unique. A quick sanity check: the first call, `transform('g', 40 ^ 0xdeadbeef, 0)`, returns `0x2e`, which is `table[0]`.

The key also passes the dispatcher conditions: it is 40 characters long, starts with `gctf{` and ends with `}`, so f1 returns 0 and the dispatch lands on `0x100012490`.

## Step 10: Verify against the binary

Run it outside a debugger (f2 breaks the dispatch otherwise):

```bash
echo 'gctf{*}' | wine virt.exe
```

Expected output ends with:

```
[+] Access granted. The key you entered is the flag.
```
