# [mircosoft](https://play.glacierctf.com/challenges#mircosoft-35)

This challenge was tested on Windows 11 Version 10.0.26100

## Step 1: Set up and extract

```bash
tar xzf mircosoft.tar.gz
cd mircosoft
find . -type f
```

```
./mircosoft/mircosoft.exe
./mircosoft/license.bin
./mircosoft/admin_machine.dmp
./mircosoft/sha256sum
```

Check the hashes against the provided file:

```bash
cat sha256sum
sha256sum mircosoft.exe license.bin admin_machine.dmp
```

```
5412f535d238bdf2418f179044dcd2ee25c6cc3d60d2669196bc9e5131f99712  mircosoft.exe
56b71ff7a851d4b7c074637cd1a96f458b32e2e306754b788c01af8fe8b89891  license.bin
a51edf96a395692dabfb67b654f4eb3f4742dd483da8d7d3d49579a369d2d5e4  admin_machine.dmp
```

## Step 2: Triage the stub

```bash
file mircosoft.exe
strings -n 5 mircosoft.exe | head -40
od -A x -t x1 license.bin
```

`strings` shows almost nothing useful. The license starts with `4d 53 4c 43 01 00 00 00`, which is the magic `MSLC` followed by version 1.

Check the import table and sections:

```python
import pefile
p = pefile.PE('mircosoft.exe')
for s in p.sections: print(s.Name, hex(s.VirtualAddress), hex(s.Misc_VirtualSize))
print('entry', hex(p.OPTIONAL_HEADER.AddressOfEntryPoint))
print('imports', [e.dll for e in getattr(p, 'DIRECTORY_ENTRY_IMPORT', [])])
```

There are no imports, and `.text` is only about 0x12aa bytes. A stub with no imports and very little code is a packer. It resolves `kernel32` by walking the PEB module list and finds the APIs it needs by comparing hashed export names.

## Step 3: Understand and reverse the stub's decryption

Disassemble `.text` with capstone:

```python
import pefile, capstone, sys
p = pefile.PE(sys.argv[1])
s = p.sections[0]
code = s.get_data()[:s.Misc_VirtualSize]
md = capstone.Cs(capstone.CS_ARCH_X86, capstone.CS_MODE_64)
for i in md.disasm(code, 0x140000000 + s.VirtualAddress):
    print(f"{i.address:x}: {i.mnemonic} {i.op_str}")
```

```bash
python3 -I dis.py mircosoft.exe > stub.asm
```

The main function is a control-flow-flattened state machine (`cmp ebx, <state>` / `je`). Following the states from the first one (`0x7a3e`) gives this order:

1. Anti-debug. `PEB.BeingDebugged`, `PEB.NtGlobalFlag & 0x70` and an `rdtsc` timing check each set bits in a byte kept in `r11`. With no debugger present, `r11 = 0`.
2. Resolve `VirtualAlloc`, `VirtualProtect`, `LoadLibraryA`, `GetProcAddress` and similar APIs from `kernel32` by hash.
3. Decode three keys with `fn_1068`: `dst[i] = src[i] ^ ((i*0x5a + 0x3c) & 0xff) ^ r11`. The sources are 16 bytes at `0x140007800`, 32 bytes at `0x140007810` and 32 bytes at `0x140007830`.
4. `VirtualAlloc` a buffer and copy 0x4800 bytes from `0x140003000` (`.rdata`) into it.
5. `fn_1144` unshuffles 0x48 blocks of 0x100 bytes. It builds a Fisher-Yates permutation driven by the LCG `seed = seed*0x5851f42d4c957f2d + 0x14057b7ef767814f`, with seed `0xdead1337cafe4269`, then moves block `i` to position `inv[i]`.
6. `fn_10f0`: `b = ror8(b, key3[i%32] & 7) - key2[i%32]`.
7. `fn_10a4`: a chained XOR. `out = c ^ key1[i%16] ^ d`, then `d = c + key1[(i+3)%16]`, where `c` is the input byte.
8. Check `MZ` and `PE`, map the sections, apply relocations, resolve imports, set protections and run the TLS callbacks.
9. Allocate a 0x1000-byte buffer, store the bitwise NOT of the 0x40 bytes at `0x140007850` at offset +0x100, and call the stage 2 entry with `rcx = buf+0x100` and `rdx = 0xcafe133700005a42`.

Re-implement steps 3 to 7:

```python
import pefile, sys
p = pefile.PE(sys.argv[1]); B = 0x140000000
def rd(va, n): return p.get_data(va - B, n)
r11 = 0  # anti-debug byte, 0 on a clean run
def k(src, n): return bytes(((i*0x5a + 0x3c) & 0xff) ^ b ^ r11 for i, b in enumerate(rd(src, n)))
k1 = k(0x140007800, 16); k2 = k(0x140007810, 32); k3 = k(0x140007830, 32)
buf = bytearray(rd(0x140003000, 0x4800))
# unshuffle (fn_1144)
n = 0x48; perm = list(range(n)); s = 0xdead1337cafe4269; M = (1 << 64) - 1
for b in range(n - 1, 0, -1):
    s = (s*0x5851f42d4c957f2d + 0x14057b7ef767814f) & M
    j = s % (b + 1); perm[b], perm[j] = perm[j], perm[b]
inv = [0]*n
for i in range(n): inv[perm[i]] = i
tmp = bytearray(len(buf))
for i in range(n): tmp[inv[i]*256:(inv[i]+1)*256] = buf[i*256:(i+1)*256]
buf = tmp
# rotate and subtract (fn_10f0)
for i in range(len(buf)):
    c = buf[i]; sh = k3[i % 32] & 7
    c = ((c >> sh) | (c << (8 - sh))) & 0xff
    buf[i] = (c - k2[i % 32]) & 0xff
# chained xor (fn_10a4)
d = 0
for i in range(len(buf)):
    c = buf[i]; buf[i] = c ^ k1[i % 16] ^ d; d = (c + k1[(i + 3) % 16]) & 0xff
open(sys.argv[2], 'wb').write(buf)
print(buf[:4], k1.hex(), k2.hex(), k3.hex())
blob = bytes(~b & 0xff for b in rd(0x140007850, 0x40)); print('arg blob', blob.hex())
```

```bash
python3 -I unpack.py mircosoft.exe stage2.bin
file stage2.bin
sha256sum stage2.bin
```

```
bytearray(b'MZ\x90\x00') 01e0b04660652e12bf68b4a4f59c82ca ...
arg blob d15bd10b5e1ed11b521ed113569b9a5d...
stage2.bin: PE32+ executable (console) x86-64, for MS Windows, 7 sections
9d5df8e2717f29b5ee8af7a0b2c423de754aac7676e65c4429bc74361f191d80  stage2.bin
```

A valid `MZ` header shows the decryption is correct.

## Step 4: Decompile stage 2

Stage 2 makes direct syscalls and uses exceptions for control flow, so a decompiler saves a lot of time. Ghidra headless works without a GUI:

```bash
cd ..
curl -sSL -o ghidra.zip https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_11.2.1_build/ghidra_11.2.1_PUBLIC_20241105.zip
unzip -q ghidra.zip
mkdir -p gh_scripts ghproj
cat > gh_scripts/Decomp.py <<'EOF'
# Ghidra Jython post-script: decompile every function into one file
from ghidra.app.decompiler import DecompInterface
out = open(getScriptArgs()[0], 'w')
d = DecompInterface()
d.openProgram(currentProgram)
for f in currentProgram.getFunctionManager().getFunctions(True):
    r = d.decompileFunction(f, 120, monitor)
    out.write("// ===== %s @ %s\n" % (f.getName(), f.getEntryPoint()))
    out.write(((r.getDecompiledFunction().getC() if r.decompileCompleted() else "// failed") + "\n").encode("utf-8"))
out.close()
EOF
ghidra_11.2.1_PUBLIC/support/analyzeHeadless ghproj stage2 -import stage2.bin -overwrite \
  -scriptPath gh_scripts -postScript Decomp.py "$PWD/stage2.c"
grep -c "=====" stage2.c
```

### What stage 2 does

`FUN_140002a50` (the real main):

- `FUN_140002de0` reads syscall numbers (SSNs) out of ntdll export stubs (`4c 8b d1 b8 <ssn>`), matching export names by djb2 hash. Syscalls go through the stub at `0x140004067`.
- `tls_callback_0` registers a vectored exception handler, `FUN_140003c70`.
- It sets a process instrumentation callback (`NtSetInformationProcess`, class 0x28) pointing at a stub that calls `FUN_140002160` on every syscall return.
- It issues one syscall with `r15 = 0x13371337` (`FUN_1400040f7`), then runs `int3` (`FUN_14000410c`) and `ud2` (`FUN_14000410e`). Each step must set `DAT_140006494 = 1` or the program exits.
- `FUN_140002230` is the license check.
- `FUN_140001000` is anti-debug (BeingDebugged, heap ForceFlags, NtGlobalFlag, ProcessDebugPort, ProcessDebugObjectHandle, a timing check, debug registers through NtGetContextThread, and whether the first blob byte equals `0x5a ^ 0x8b`). On any hit it XORs the key tables at `0x140006000` to `0x14000603f` with garbage. On a clean run those tables keep their static values from `.data`.
  `FUN_140002230` (license check). The file `license.bin` (name XOR 0x3c) is read as 0x68 bytes:

| Offset | Size | Field                     |
| ------ | ---- | ------------------------- |
| 0x00   | 4    | magic `MSLC` (0x434c534d) |
| 0x04   | 4    | version, must be 1        |
| 0x08   | 16   | HWID hash                 |
| 0x18   | 8    | CTR nonce                 |
| 0x20   | 64   | ciphertext                |
| 0x60   | 8    | MAC                       |

- HWID: `FUN_140001df0` hashes the whole fingerprint buffer at `0x140006070` with keys `0x6020`/`0x6030` and an IV of `67452301 efcdab89 98badcfe 10325476`. A mismatch returns -3 ("License not valid for this hardware.").
- MAC: `FUN_140001f90` is an XTEA CBC-MAC over bytes 0x00 to 0x5f with key `DAT_140006480`, followed by one more XTEA encryption. A mismatch returns -4.
- Decrypt: `FUN_140001e60` is XTEA in CTR mode with key `DAT_140006480`. Block `i` encrypts `(nonce_lo + i, nonce_hi)`. It then prints "License valid. Flag: " (XOR 0x7e) followed by the plaintext.

`FUN_140001bd0` is standard 32-round XTEA. `FUN_140001d00` is the absorb function used for both hashes: for each 4-byte little-endian chunk (zero padded), `s0 ^= chunk`, XTEA(s0,s1) with key A, XTEA(s2,s3) with key B, `s3 ^= s1`, `s0 ^= s2`.

### How the key at DAT_140006480 is built

The state at `DAT_1400064e0` starts at zero (it is in BSS). The program appends data to the fingerprint buffer at `0x140006070` and absorbs each piece into the state with keys `0x6000`/`0x6010`:

1. Instrumentation callback (`FUN_140002160`, only when `r15 == 0x13371337`): CPUID leaves 0x80000002, 0x80000003 and 0x80000004, giving the 48-byte CPU brand string. Absorbed as 48 bytes.
2. VEH on `0x80000003` (int3):
   - Builds `\??\C:\` (words XOR 0x37) and calls NtOpenFile followed by NtQueryVolumeInformationFile with class 1 (FileFsVolumeInformation). It keeps the dword at offset 8, `VolumeSerialNumber`. 4 bytes.
   - `FUN_1400032b0` calls NtOpenKey on `\Registry\Machine\SOFTWARE\Microsoft\Cryptography` and NtQueryValueKey on `MachineGuid` (KeyValuePartialInformation). It narrows the UTF-16 string to bytes and drops the terminator, giving 36 bytes.
   - Absorbs serial + GUID, 40 bytes.
3. VEH on `0xC000001D` (ud2):
   - NtQuerySystemInformation class 0x4c (SystemFirmwareTableInformation, provider `RSMB`) returns raw SMBIOS data. `FUN_1400036e0` returns the first non-empty serial-number string it finds, in this order: Type 2 baseboard (string index at offset 7), Type 1 system (offset 7), Type 3 chassis (offset 7). If all are empty it falls back to the 16-byte Type 1 UUID at offset 8.
   - `FUN_140003a60` loads `iphlpapi.dll` (XOR 0x55), calls `GetAdaptersInfo` and takes the 6-byte `Address` of the first adapter with `AddressLength > 5` and a nonzero MAC.
   - Absorbs SMBIOS bytes + MAC.
   - XORs the 0x40-byte blob passed in from stage 1 with `0x5a` (the second byte of `rdx`), calls it on `DAT_1400064e0`, re-XORs the blob, and copies the result to `DAT_140006480`.

Decode the blob to see the final transform:

```python
import pefile, capstone
p = pefile.PE('mircosoft.exe')
code = bytes((~b & 0xff) ^ 0x5a for b in p.get_data(0x7850, 0x40))
for i in capstone.Cs(capstone.CS_ARCH_X86, capstone.CS_MODE_64).disasm(code, 0):
    print(f'{i.address:3x}: {i.mnemonic} {i.op_str}')
```

It is one ARX round over the four dwords `a, b, c, d`:

```
a = (rol(a,7) ^ b) + c
b = (rol(b,7) ^ c) + d
c = (rol(c,7) ^ d) + a
d = (rol(d,7) ^ a) + b
```

## Step 5: Pull the fingerprint out of the dump

List the minidump streams:

```python
import struct
d = open('admin_machine.dmp', 'rb').read()
sig, ver, n, rva = struct.unpack_from('<IIII', d, 0)
for i in range(n):
    t, sz, r = struct.unpack_from('<III', d, rva + 12*i); print('stream', t, hex(sz), hex(r))
```

```
stream 7 0x38 0x60      SystemInfo
stream 3 0x34 0x98      ThreadList
stream 15 0x2c 0x110    MiscInfo
stream 5 0x74 0x140     MemoryList
stream 4 0x1b4 0xc2e0   ModuleList
```

The memory list holds hand-built regions, one per data source the binary queries:

| Region          | Contents                                                     | Value used                                                      |
| --------------- | ------------------------------------------------------------ | --------------------------------------------------------------- |
| `0x7ffe0000`    | KUSER_SHARED_DATA with `ProcessorBrand:` at +0x264           | brand `Intel(R) Core(TM) Ultra 7 155H` at +0x274                |
| `0x1c000000000` | fake `regf` hive with CurrentVersion and Cryptography values | `MachineGuid` at +0x500: `658c05ff-e49e-40aa-b041-9a5f56886dea` |
| `0x20000000000` | RawSMBIOSData (`01 03 03 00`, length 0x29b)                  | Type 1 UUID `3c31a857b2b700488ce185385968c8a8`                  |
| `0x21000000000` | IP_ADAPTER_INFO                                              | MAC `52:54:00:36:e6:64` at +0x198                               |
| `0x22000000000` | FILE_FS_VOLUME_INFORMATION                                   | VolumeSerialNumber `0xd48d4c91` at +0x48                        |

Some data in the dump is never used: `InstallDate`, `UBR`, `ProductName`, the adapter GUID and IP addresses, and the SMBIOS manufacturer and product strings. In the SMBIOS tables, the serial-number index byte (offset 7) is 0 for Type 1, Type 2 and Type 3, so the parser falls through to the Type 1 UUID. The MachineGuid value appears as UTF-16 starting at +0x4cc, and a narrow copy of the full string sits at +0x500. Its DataLength of 0x4a gives 37 wide chars including the null, so 36 characters. The brand is padded with zeros to 48 bytes, the same way CPUID returns it.

Extract everything into a 110-byte fingerprint file laid out as `brand[48] | serial[4] | guid[36] | uuid[16] | mac[6]`:

```python
import struct, sys
d = open(sys.argv[1], 'rb').read()

# MINIDUMP_HEADER -> stream directory
_, _, nstreams, dir_rva = struct.unpack_from('<IIII', d, 0)
mem = {}
for i in range(nstreams):
    stype, size, rva = struct.unpack_from('<III', d, dir_rva + 12 * i)
    if stype == 5:  # MemoryListStream
        n = struct.unpack_from('<I', d, rva)[0]
        for j in range(n):
            va, sz, off = struct.unpack_from('<QII', d, rva + 4 + 16 * j)
            mem[va] = (off, sz)
            print(f'region {va:#x} size {sz:#x} file offset {off:#x}')

def read(va, n):
    for base, (off, sz) in mem.items():
        if base <= va < base + sz:
            return d[off + va - base: off + va - base + n]
    raise KeyError(hex(va))

brand = read(0x7ffe0274, 48).split(b'\0')[0]            # KUSER_SHARED_DATA "ProcessorBrand:"
serial = struct.unpack('<I', read(0x22000000048, 4))[0] # FILE_FS_VOLUME_INFORMATION.VolumeSerialNumber
guid = read(0x1c000000500, 36)                          # MachineGuid (narrow copy)
smb = read(0x20000000000, 0x2a3)                        # RawSMBIOSData (8-byte header + tables)
t1 = smb.index(b'\x01\x1b\x01\x00', 8)                  # SMBIOS type 1, length 0x1b, handle 1
uuid = smb[t1 + 8: t1 + 24]
mac = read(0x21000000198, 6)                            # IP_ADAPTER_INFO.Address
print('brand  ', brand)
print('serial ', hex(serial))
print('guid   ', guid)
print('uuid   ', uuid.hex())
print('mac    ', mac.hex(':'))
open(sys.argv[2], 'wb').write(brand.ljust(48, b'\0') + struct.pack('<I', serial) + guid + uuid + mac)
```

```bash
python3 -I dumpvals.py admin_machine.dmp hwid.bin
od -A x -t x1z hwid.bin
```

```
brand   b'Intel(R) Core(TM) Ultra 7 155H'
serial  0xd48d4c91
guid    b'658c05ff-e49e-40aa-b041-9a5f56886dea'
uuid    3c31a857b2b700488ce185385968c8a8
mac     52:54:00:36:e6:64

000000 49 6e 74 65 6c 28 52 29 20 43 6f 72 65 28 54 4d  >Intel(R) Core(TM<
000010 29 20 55 6c 74 72 61 20 37 20 31 35 35 48 00 00  >) Ultra 7 155H..<
000020 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  >................<
000030 91 4c 8d d4 36 35 38 63 30 35 66 66 2d 65 34 39  >.L..658c05ff-e49<
000040 65 2d 34 30 61 61 2d 62 30 34 31 2d 39 61 35 66  >e-40aa-b041-9a5f<
000050 35 36 38 38 36 64 65 61 3c 31 a8 57 b2 b7 00 48  >56886dea<1.W...H<
000060 8c e1 85 38 59 68 c8 a8 52 54 00 36 e6 64        >...8Yh..RT.6.d<
```

## Step 6: Derive the key and decrypt the license

The script checks itself as it runs. The HWID hash proves the fingerprint is byte-exact, and the MAC proves the derived key is right, before it decrypts anything.

```python
import struct, sys, pefile
M = 0xffffffff

stage2 = pefile.PE(sys.argv[1])
hw = open(sys.argv[2], 'rb').read()
lic = open(sys.argv[3], 'rb').read()

def key4(va):
    return list(struct.unpack('<4I', stage2.get_data(va, 16)))
K00, K10, K20, K30 = key4(0x6000), key4(0x6010), key4(0x6020), key4(0x6030)

def xtea(v0, v1, k):                      # FUN_140001bd0, 32 rounds
    s = 0
    for _ in range(32):
        v0 = (v0 + (((s + k[s & 3]) & M) ^ ((v1 + (((v1 << 4) ^ (v1 >> 5)) & M)) & M))) & M
        s = (s + 0x9e3779b9) & M
        v1 = (v1 + (((s + k[(s >> 11) & 3]) & M) ^ ((v0 + (((v0 << 4) ^ (v0 >> 5)) & M)) & M))) & M
    return v0, v1

def absorb(st, data, ka, kb):             # FUN_140001d00
    for i in range(0, len(data), 4):
        st[0] ^= struct.unpack('<I', data[i:i + 4].ljust(4, b'\0'))[0]
        st[0], st[1] = xtea(st[0], st[1], ka)
        st[2], st[3] = xtea(st[2], st[3], kb)
        st[3] ^= st[1]
        st[0] ^= st[2]
    return st

rol = lambda x, r: ((x << r) | (x >> (32 - r))) & M
def blob(s):                              # 0x40-byte code passed in from stage 1
    a, b, c, d = s
    a = ((rol(a, 7) ^ b) + c) & M
    b = ((rol(b, 7) ^ c) + d) & M
    c = ((rol(c, 7) ^ d) + a) & M
    d = ((rol(d, 7) ^ a) + b) & M
    return [a, b, c, d]

# 1. HWID check (FUN_140001df0), must equal license[8:0x18]
h = absorb([0x67452301, 0xefcdab89, 0x98badcfe, 0x10325476], hw, K20, K30)
print('hwid computed', struct.pack('<4I', *h).hex())
print('hwid license ', lic[8:0x18].hex())

# 2. Key derivation: three absorbs in the order the data is collected, then blob
st = [0, 0, 0, 0]
st = absorb(st, hw[0:48], K00, K10)       # instrumentation callback: CPUID brand
st = absorb(st, hw[48:88], K00, K10)      # int3: volume serial + MachineGuid
st = absorb(st, hw[88:110], K00, K10)     # ud2: SMBIOS UUID + MAC
key = blob(st)
print('key          ', struct.pack('<4I', *key).hex())

# 3. MAC check (FUN_140001f90), must equal license[0x60:0x68]
a = b = 0
for i in range(0, 0x60, 8):
    x, y = struct.unpack('<II', lic[i:i + 8])
    a, b = xtea(a ^ x, b ^ y, key)
a, b = xtea(a, b, key)
print('mac computed ', struct.pack('<II', a, b).hex())
print('mac license  ', lic[0x60:0x68].hex())

# 4. Decrypt (FUN_140001e60): XTEA-CTR, counter added to the low nonce word
n0, n1 = struct.unpack('<II', lic[0x18:0x20])
ct, pt = lic[0x20:0x60], b''
for i in range(8):
    ks = struct.pack('<II', *xtea((n0 + i) & M, n1, key))
    pt += bytes(p ^ k for p, k in zip(ct[i * 8:i * 8 + 8], ks))
print(pt.rstrip(b'\0').decode())
```

```bash
python3 -I solve.py stage2.bin hwid.bin license.bin
```

```
hwid computed 8305d5d5c5316f76bd27ddbbc5221f56
hwid license  8305d5d5c5316f76bd27ddbbc5221f56
key           3b8652afcde7de87294a383867f1a9f7
mac computed  652705a66cfca44e
mac license   652705a66cfca44e
gctf{*}
```

Note that the absorb calls must be split the same way the binary splits them (48, then 40, then 22 bytes). Each call zero-pads its last chunk, so absorbing all 110 bytes in one call gives a different key. The 48 and 40 byte pieces are multiples of 4, but 22 is not.

## Pitfalls

- Running under a debugger changes the result without any error. Stage 1 folds a debugger flag into its keys, and stage 2 corrupts `0x6000` to `0x603f`. Both have to be treated as clean (zero) when you re-implement them.
- The SMBIOS manufacturer and board strings look like they should be the hardware ID. The parser only reads serial-number fields, all of which are empty, so it ends up using the Type 1 UUID.
- The volume serial in this dump sits next to the adapter GUID and IP data, but only the serial is used.
