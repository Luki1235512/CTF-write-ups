# [Flag on the flag](https://play.glacierctf.com/challenges#Flag%20on%20the%20flag-22)

We have been traveling to quite a few on-site CTFs in the past few years.
To be sure that we get at lest one flag, we always make sure to bring our own one.
It's our lucky charm and now we want to share it with you!

## 1. Find the flag photograph

The challenge mentions that LosFuzzys bring their own flag to on-site CTF competitions. Searching for photographs of the team leads to their 2025 CTF introduction slides, which contain a group photograph holding a purple LosFuzzys banner.

Download the presentation:

```bash
wget -O intro.pdf 'https://losfuzzys.net/resources/trainings/2025/intro_to_ctfs.pdf'
```

The photograph is on PDF page 4. Extract the original embedded image without reducing its resolution:

```bash
pdfimages -f 4 -l 4 -j intro.pdf banner
```

Open the extracted image:

```bash
xdg-open banner-000.jpg
```

At the bottom of the purple banner, there is a hexadecimal string. Most of it is readable, but a fold obscures one byte near the end.

The recovered bytes are:

```text
0E 2D 31 04 37 38 38 3B 31 39 3B 72 2E 0D ?? 3F
```

## 2. Identify the encoding

The known flag format starts with `LosFuzzys{`.

The first hexadecimal byte is `0x0E`, and the first character of the expected prefix is `L`, whose ASCII value is `0x4C`.

XORing them gives:

```text
0x0E ^ 0x4C = 0x42
```

We can therefore test whether the hexadecimal string is XOR-encoded using the single-byte key `0x42`.

Run:

```python
data = bytes.fromhex("0E2D31043738383B31393B722E0D")
key = 0x42

print(bytes(b ^ key for b in data).decode())
```

Output:

```text
LosFuzzys{y0lO
```

This confirms that the visible hexadecimal bytes decode correctly with XOR key `0x42`.

## 3. Recover the missing character

The visible ending is `y0lO`, followed by one hidden character and the closing brace.

The most plausible completion is `y0lO!`, a stylized version of "YOLO!".

To reconstruct the hidden hexadecimal byte, XOR the ASCII value of `!` with the key:

```python
print(hex(ord("!") ^ 0x42))
```

Output:

```text
0x63
```

Insert `63` into the missing position to obtain the complete hexadecimal string:

```text
0E2D31043738383B31393B722E0D633F
```

Decode it:

```python
data = bytes.fromhex("0E2D31043738383B31393B722E0D633F")
print(bytes(b ^ 0x42 for b in data).decode())
```

Output:

```text
LosFuzzys{y0lO!}
```

The missing character was inferred from the recognizable phrase rather than read directly from the folded banner. Submitting the reconstructed flag to the CTF platform confirmed that it was correct.
