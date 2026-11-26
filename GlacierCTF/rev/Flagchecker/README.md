# [Flagchecker](https://play.glacierctf.com/challenges#Flagchecker-23)

To make the CTF easier for you, we provide you with a flag checking binary.

## Step 1: Extract and identify the binary

Unpack the archive.

```bash
tar xzf flagchecker.tar.gz
cd flagchecker
find . -type f
```

Output:

```
./flagchecker/challenge
./flagchecker/sha256sum
```

Check the file type and confirm the hash matches the provided one.

```bash
file challenge
cat sha256sum
sha256sum challenge
```

`file` reports `ELF 64-bit LSB executable, x86-64, dynamically linked ... with debug_info, not stripped`. It is a non-PIE binary, so the virtual addresses in the disassembly are fixed. Both hashes are `12078abdfe0ae962f7d9c1f846fcc79ebdc14bfc60953d6dc38b6e4b949a4412`.

## Step 2: Look at the strings

```bash
strings -n 5 challenge | head -30
```

The useful strings are `Enter flag: `, `The flag is valid!` and `this flag is unfortunately invalid :(`. The flag itself does not appear in plaintext, so it is encoded somewhere.

## Step 3: Disassemble main

```bash
objdump -d --no-show-raw-insn -M intel challenge | awk '/<main>:/,/ret/'
```

The relevant part of `main` after the `setvbuf` calls and stack zeroing:

```nasm
; read input
401351: lea    rax,[rbp-0x120]          ; char input[256]
401358: mov    esi,0xff
401360: call   fgets@plt

; encode input into int enc[256] at rbp-0x520
40137d: movzx  eax,BYTE PTR [rax]       ; c = input[i]
401380: cmp    al,0xa                   ; stop at newline
4013a6: xor    eax,0x12                 ; c ^ 0x12
4013b0: mov    DWORD PTR [rbp+rax*4-0x520],edx

; outer loop over rows j = 0 .. 0x538
4013d0: mov    DWORD PTR [rbp-0x4],0x0  ; acc = 0
; inner loop over columns i = 0 .. 0xff
4013e5: mov    eax,DWORD PTR [rbp+rax*4-0x520]
4013ec: test   eax,eax                  ; stop when enc[i] == 0
4013ff: shl    rax,0x8                  ; j * 256
40140a: add    rax,rcx                  ; + i
40140d: mov    eax,DWORD PTR [rax*4+0x402020] ; table[j][i]
401414: xor    eax,edx                  ; table[j][i] ^ enc[i]
401416: xor    DWORD PTR [rbp-0x4],eax  ; acc ^= ...
40142b: cmp    DWORD PTR [rbp-0x4],0x0  ; acc == 0 -> valid
401436: cmp    QWORD PTR [rbp-0x18],0x538

401449: mov    edi,0x55042d             ; "The flag is valid!"
401455: mov    edi,0x550440             ; "...invalid :("
```

## How the check works

The check compares the encoded input against every row of a fixed table and accepts if any row matches. In C it is roughly:

```c
int enc[256] = {0};
for (i = 0; i < 256 && input[i] != '\n'; i++)
    enc[i] = input[i] ^ 0x12;

for (j = 0; j < 0x539; j++) {          // 1337 rows
    acc = 0;
    for (i = 0; i < 256 && enc[i] != 0; i++)
        acc ^= table[j][i] ^ enc[i];   // table at 0x402020, uint32_t[1337][256]
    if (acc == 0) break;
}
puts(acc == 0 ? "The flag is valid!" : "this flag is unfortunately invalid :(");
```

If a row equals the encoded input, every `table[j][i] ^ enc[i]` term is 0 and the row passes. So each row is a candidate flag stored as `char ^ 0x12`, one character per 32-bit word, terminated by a 0 word. Decoding a row is `table[j][i] ^ 0x12`.

You can see this directly in the first bytes of the table:

```bash
objdump -s -j .rodata --start-address=0x402020 --stop-address=0x402040 challenge
```

```
 402020 74000000 7e000000 75000000 69000000  t...~...u...i...
 402030 70000000 20000000 74000000 26000000  p... ...t...&...
```

0x74 ^ 0x12 = `f`, 0x7e ^ 0x12 = `l`, 0x75 ^ 0x12 = `g`, 0x69 ^ 0x12 = `{`. Row 0 decodes to `flg{...}`, which is a decoy in the wrong format. The real flag is the row that starts with `gctf{`.

The check itself is weak because it XORs the differences together instead of requiring each one to be zero. Inputs whose differences cancel out also print "valid", so the message alone is not proof of the right flag. Pulling the flag out of the table avoids that problem.

## Step 4: Find the table's file offset

`0x402020` is a virtual address. To read it from the file on disk, find the section it lives in.

```bash
readelf -S -W challenge | grep -E 'Name|rodata'
```

```
  [Nr] Name              Type            Address          Off    Size   ES Flg Lk Inf Al
  [15] .rodata           PROGBITS        0000000000402000 002000 14e466 00   A  0   0 32
```

`.rodata` starts at vaddr 0x402000 and file offset 0x2000, so the table is at file offset 0x2000 + (0x402020 - 0x402000) = 0x2020. Its size is 1337 × 256 × 4 = 0x14e400 bytes, which fits inside `.rodata` (size 0x14e466).

## Step 5: Decode every row and print the gctf one

Create `solve.py`:

```python
import struct

data = open("challenge", "rb").read()
TABLE_OFF = 0x2020          # file offset of vaddr 0x402020
ROWS, COLS = 0x539, 256     # 1337 rows of 256 uint32

for j in range(ROWS):
    row = struct.unpack_from("<256I", data, TABLE_OFF + j * COLS * 4)
    s = bytearray()
    for v in row:
        if v == 0:          # 0 word ends the row
            break
        s.append((v ^ 0x12) & 0xff)
    if s.startswith(b"gctf{"):
        print(j, s.decode())
```

Run it:

```bash
python3 solve.py
```

Row 706 is the only row in the `gctf{` format. The other 1336 rows are decoys with the prefixes `sec{` (363), `los{` (328), `ctf{` (327) and `flg{` (318).

## Step 6: Verify against the binary

Feed the decoded string back into the checker:

```bash
python3 solve.py | awk '{print $2}' | ./challenge
```

```
Enter flag:
The flag is valid!
```
