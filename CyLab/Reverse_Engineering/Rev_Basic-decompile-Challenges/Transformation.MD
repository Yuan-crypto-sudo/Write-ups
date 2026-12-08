# Transformation — Reverse Engineering [Easy]

> Flag: academy{16_bits_inst34d_of_8_790ba37e}

### Details:

The challenge provides a file and a Python formula:

```python
''.join([chr((ord(flag[i]) << 8) + ord(flag[i + 1])) for i in range(0, len(flag), 2)])
```
The given Python expression above can be translated into this algebraic formula:
`C = (A << 8) + B`
This is a transformation that combines two characters into one Unicode character, which packs two 8-bit characters into one 16-bit character.

### 1. Static Analysis

```bash
$ ./enc 
./enc: 1: 慣慤敭祻ㄶ形楴獟楮獴㌴摟潦弸強㤰扡㌷敽: not found
```
The output returns a string of Chinese characters.

```bash
$ file enc       
enc: Unicode text, UTF-8 text, with no line terminators
```
This file is the output of a binary, encoded in UTF-8, which is why `./enc` didn't work as intended, because this is not a program.

```bash
$ xxd enc                    
00000000: e685 a3e6 85a4 e695 ade7 a5bb e384 b6e5  ................
00000010: bda2 e6a5 b4e7 8d9f e6a5 aee7 8db4 e38c  ................
00000020: b4e6 919f e6bd a6e5 bcb8 e5bc b7e3 a4b0  ................
00000030: e689 a1e3 8cb7 e695 bd                   .........

```
The continuous pattern of e# 8# a# indicates a 3-byte UTF-8 encoding.
The '...........' means they're non-ASCII bytes.
To decode the bytes, we would have to convert each byte into its Unicode integer value and reverse the Python logic formula given.

### 2. Dynamic Analysis

This command was used to analyze the Python script made by me, because there is no program given for analysis.

```python
python3 -m pdb unicode-to-string.py
```
Opens the Python script in pdb.

```pdb
(Pdb) ll
```
Views the Python script.

```pdb
(Pdb) b 19
```
Creates a breakpoint at line 19.

```pdb
(Pdb) c
Number of encoded characters: 19
```
executes the `print("...", len(encoded))`, and returns the count of combined characters.

```pdb
(Pdb) p len(flag)
38
```
prints the count of the disassembled Unicode characters.

```pdb
(Pdb) c
academy{16_bits_inst34d_of_8_790ba37e}
```
continues to the `print(flag)`

### 3. Script and Explanation

```python
with open("enc", "r", encoding="utf-8") as file:
 encoded = file.read()

print("Number of encoded characters:", len(encoded))

flag = ""

for character in encoded:
 value = ord(character)

 char1 = value >> 8
 char2 = value & 0xFF

 flag += chr(char1)
 flag += chr(char2)

#shortcut: "".join(chr(ord(c) >> 8) + chr(ord(c) & 0xFF) for c in encoded)

print(flag)
```


### 4. Learning

1. pdb can be used for dynamic analysis instead of gdb when the given file is not a program, and the script is intended to be analyzed instead.
2. xxd can be used to analyze hex dump files.
3. << 8 is necessary for adding 8 bits to prevent collisions when using bitwise operations.

