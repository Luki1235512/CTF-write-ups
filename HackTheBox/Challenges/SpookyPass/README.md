# [SpookyPass](https://app.hackthebox.com/challenges/SpookyPass)

All the coolest ghosts in town are going to a Haunted Houseparty - can you prove you deserve to get in?

---

## 1. Identify the binary and pull its strings

Check what kind of file you are dealing with, then dump every printable string of 6 or more characters.

```bash
file pass
strings -n 6 pass
```

`file` output:

```
pass: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=3008217772cc2426c643d69b80a96c715490dd91, for GNU/Linux 4.4.0, not stripped
```

It is a dynamically linked, not stripped x86-64 ELF, so imported libc function names and literal strings are visible.

Relevant part of the `strings` output:

```
strchr
printf
strcmp
...
Welcome to the
[1;3mSPOOKIEST
[0m party of the year.
Before we let you in, you'll need to give us the password:
s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
Welcome inside!
You're not a real ghost; clear off!
...
fgets@GLIBC_2.2.5
strcmp@GLIBC_2.2.5
```

The imports show the input path: `fgets` reads the line, `strchr` finds and strips the trailing newline, and `strcmp` compares the result against a fixed string. In `.rodata` the string `s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5` sits between the password prompt and the success message `Welcome inside!`, which makes it the comparison target.

There is no `HTB{` string in the output. The binary builds the flag at runtime and prints it only after the `strcmp` succeeds, so you have to run it with the correct password.

## 2. Run the binary with the recovered password

```bash
./pass
# s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
```

<img width="761" height="111" alt="Screenshot from 2026-12-13 11-54-51" src="https://github.com/user-attachments/assets/dca0e8af-8796-426a-85b9-aa080401bfd8" />
