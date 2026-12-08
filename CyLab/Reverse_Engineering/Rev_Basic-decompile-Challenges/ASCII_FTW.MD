# ASCII FTW — Reverse Engineering [Easy]

> Flag: academy{ASCII_IS_EASY_6A73FC58}

### Details:

This program has constructed the flag using hex ASCII values. Identify the flag text by disassembling the program. 

Hint:
The combined range of hex-ASCII for English alphabets and numerical digits is from 30 to 7A. Online hex-ASCII converters can be helpful.

### 1. Analysis

The challenge gives an ELF binary, 'asciiFTW', with no source code.

```bash
$ ./asciiftw 
The flag starts with 61
```
61 is the hex ASCII value of 'a', and the first letter of the flag. It doesn't ask for an input, much less a password, so the flag must be in the binary.

### 2. Static Analysis

```bash
$ objdump -d -M intel --disassemble=main asciiftw


0000000000001169 <main>:
mov BYTE PTR [rbp-0x30], 0x61
mov BYTE PTR [rbp-0x2f], 0x63
mov BYTE PTR [rbp-0x2e], 0x61
mov BYTE PTR [rbp-0x2d], 0x64
...
mov BYTE PTR [rbp-0x12], 0x7d
```
`main` stores one byte at a time into consecutive `rbp` offsets on the stack.
The offsets go up by one each time, so these 31 bytes are consecutive characters of one string, which can hold the flag.
After that, `printf` is called with only the first byte ('[rbp-0x30]'), which explains the output: `The flag starts with 61`.

```asm
    1175:       64 48 8b 04 25 28 00    mov    rax,QWORD PTR fs:0x28
```
The `fs:0x28` instructions before and after `main` are the stack canary from the compiler to prevent stack overflow. 

Now that we found the `array` buffer, we can convert these bytes into their ASCII character values, either manually, in GDB, or in a script.


## 3. Dynamic Analysis   

```gdb
gef➤  gdb asciiftw
gef➤  disass main
```
We first opened the executable in `gdb` and disassembled the `main` to locate the assembly line after the program finishes moving each byte into their respecting 'array' indexes.

```gdb
gef➤  break * main+151
gef➤  run
```
A breakpoint was placed at main+0x151 to examine the contents of the array buffer.


```gdb
gef➤  x/s $rbp-0x30

0x7fffffffdb30: "academy{ASCII_IS_EASY_6A73FC58}"
```
We examined the stack from its starting byte offset in a string format, and it revealed the flag as a string.

```gdb
gef➤  x/31xb $rbp-0x30

0x7fffffffdb30: 0x61    0x63    0x61    0x64    0x65    0x6d    0x79    0x7b
0x7fffffffdb38: 0x41    0x53    0x43    0x49    0x49    0x5f    0x49    0x53
0x7fffffffdb40: 0x5f    0x45    0x41    0x53    0x59    0x5f    0x36    0x41
0x7fffffffdb48: 0x37    0x33    0x46    0x43    0x35    0x38    0x7d
```
This displays 31 consecutive bytes in hex format to allow comparison with the string ASCII values.

### 4. Script and Explanation

```python
import re
import sys

with open(sys.argv[1], encoding="utf-8") as f:
    text = f.read()

pattern = re.compile(r"mov\s+BYTE PTR \[rbp-0x([0-9a-fA-F]+)\],0x([0-9a-fA-F]+)")
entries = sorted(
    ((int(offset_hex, 16), int(byte_hex, 16)) for offset_hex, byte_hex in pattern.findall(text)),
    key=lambda item: item[0],
    reverse=True,
)

print("Bytes:", len(entries))
print("Flag:", "".join(chr(val) for _, val in entries))
```
```bash
$ python3 hex-to-char.py main.asm
```

`sys.argv` is a list of strings passed when we launch Python. `argv[0]` is the script filename (decode_flag.py), and `sys.argv[1]` is the first argument after it (main.asm).
`open(sys.argv[1], encoding="utf-8")` opens the target file in read mode ("r" by default) and decodes the text using UTF-8, which tells Python to read the contents in text format.
`with ... as f:` is a context manager that automatically closes the handle `f` as soon as the indented block exits, even if an error happens. `text = f.read()` reads the entire file into a single string stored in text.

`re.compile()` pre-compiles the regex pattern into a pattern object so it can match against text efficiently.
`r""` tells Python not to interpret backslashes before passing the string to re. Without `r`, `\[` or `\s` could be altered or cause escape warnings.
`mov\sBYTE PTR` matches the mov instruction, one or more whitespace characters `(\s+)`, and the literal text `BYTE PTR`.
`([0-9a-fA-F])` is a capturing group 1(offset_hex).
`,0x` matches the comma and hex prefix before the byte value, and the byte value is represented through this capturing group 2: `([0-9a-fA-F])` or the `byte_hex` value.

`pattern.findall(text)` scans text and returns a list of (offset_hex, byte_hex) tuples for every match.
`((int(offset_hex, 16), int(byte_hex, 16)) for offset_hex, byte_hex in pattern.findall(text)` unpacks each pair and parses the hex offset and byte into their base-10 integer conversions. Thus, it produces a new tuple (offset_int, byte_int) for every match.

`sorted(..., key=lambda item: item[0], reverse=True),`. `key=lambda item: item[0]` sorts by the first element of each tuple (offset_int).
`reverse=True` sorts from largest offset to smallest offset (0x30 down to 0x12), because the stack addresses grow downward from rbp, like how `rbp-0x30` is at a lower memory address than `rbp-0x2f`.

`for _, val in entries` iterates over each sorted (offset_int, byte_int) tuple, using _ as a throwaway variable for the offset_int since only val (the byte integer) is needed to print the flag. 

Before executing thing script, we first have to extract the assembly function `main` from the file, so our script would only refer to that part of the disassembly and not get confused with similar instructions in the other fucntions.
```bash
objdump -d -M intel --disassemble=main asciiftw > main.asm
```

Finally, we can execute our python script and the newly created `main.asm`:
```bash
$ python3 hex-to-char.py main.asm

Bytes: 31
Flag: academy{ASCII_IS_EASY_6A73FC58}
```

### 5. Learning
1. A flag can be built on the stack one byte at a time, so 'strings' may find nothing.
2. Constants in disassembly are hex.
3. I learned what stack canary instructions ('fs:0x28') are.
