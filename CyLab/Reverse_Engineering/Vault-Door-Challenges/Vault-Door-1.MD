# Vault Door 1 — Reverse Engineering [Medium]

> Flag: academy{d35cr4mbl3_tH3_cH4r4cT3r5_45ebc3}

### Details:

The challenge's given file properties are the same as `Vault Door Training`.

Hint:
Look up the charAt() method online.

### 1. Analysis

```java
import java.util.*;

class VaultDoor1 {
    public static void main(String args[]) {
        VaultDoor1 vaultDoor = new VaultDoor1();
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter vault password: ");
        String userInput = scanner.next();
        String input = userInput.substring("academy{".length(),userInput.length()-1);
        if (vaultDoor.checkPassword(input)) {
            System.out.println("Access granted.");
        } else {
            System.out.println("Access denied!");
        }
    }

    public boolean checkPassword(String password) {
        return password.length() == 32 &&
               password.charAt(0)  == 'd' &&
               password.charAt(29) == 'b' &&
               password.charAt(4)  == 'r' &&
               password.charAt(2)  == '5' &&
               password.charAt(23) == 'r' &&
               password.charAt(3)  == 'c' &&
               password.charAt(17) == '4' &&
               password.charAt(1)  == '3' &&
               password.charAt(7)  == 'b' &&
               password.charAt(10) == '_' &&
               password.charAt(5)  == '4' &&
               password.charAt(9)  == '3' &&
               password.charAt(11) == 't' &&
               password.charAt(15) == 'c' &&
               password.charAt(8)  == 'l' &&
               password.charAt(12) == 'H' &&
               password.charAt(20) == 'c' &&
               password.charAt(14) == '_' &&
               password.charAt(6)  == 'm' &&
               password.charAt(24) == '5' &&
               password.charAt(18) == 'r' &&
               password.charAt(13) == '3' &&
               password.charAt(19) == '4' &&
               password.charAt(21) == 'T' &&
               password.charAt(16) == 'H' &&
               password.charAt(27) == '5' &&
               password.charAt(30) == 'c' &&
               password.charAt(25) == '_' &&
               password.charAt(22) == '3' &&
               password.charAt(28) == 'e' &&
               password.charAt(26) == '4' &&
               password.charAt(31) == '3';
    }
}      
```

The `main` function is programmed the same as the last challenge, as well as the secondary function `checkPassword`.

However, the only difference is that the `checkPassword` returns a boolean that's anchored on 32 characters determined by the AND (&&) operator. Simply, the password is now divided into characters and shuffled. Manually solving this is doable because the position of each character is marked by `.charAt()`, but we can also try to use a Python script to solve this for us.

### 2. Script and Explanation

```python
import re

src = open("VaultDoor1.java").read()
pairs = re.findall(r"charAt\((\d+)\)\s*==\s*'(.)'", src)

password = ["?"] * 32
for idx, ch in pairs:
    password[int(idx)] = ch

print("academy{" + "".join(password) + "}")
```

`import re` loads Python's regular expression (regex) module, which enables us to search files such as `VaultDoor1.java` for matching patterns.

`src = open("VaultDoor1.java").read()` opens the `VaultDoor1.java` file and reads its contents and stores it into `src` as text.

In `pairs = re.findall(r"charAt\((\d+)\)\s*==\s*'(.)'", src)`: `pairs` is a variables to accept the oncoming data. `re.findall()` tells python to find text inside `src` that follows this particular structure.
`r""` creates a raw string literal in Python. 

In `charAt\(`: `charAt` matches the exact literal letters (c,h,a,A,t). `\(` matches a literal opening parenthesis. Because `(` normally starts a regex capture group, the backslash escapes it, so it only matches the character `(`.

In `(\d+)`: `()` creates a capture group. Whatever matches inside these parentheses becomes the first item (index) in each tuple returned by `re.findall()`.
`\d`, where `d` stands for digits, is a shorthand character class for any single ASCII digit (0-9).
`+` is a quantifier, which means "one or more" of the preceding item, namely `\d`. Together, `\d+` matches multi-digit indices.

`\)` escapes the closing parenthesis so it matches a literal `)` in `password.charAt()`, instead of closing a regex group.

In `\s*==\s*`, the first `\s` matches any whitespace character, and `*` means "zero or more". This lets the regex tolerate spaces or line breaks after `)`.
`==` matches the two literal equal sign used for comparison in Java.
The second `\s*` matches zero or more whitespace characters after `==` before the opening single quote.

in `'(.)'`: `'` matches a literal opening single quote.
`(.)` is a second capture group that becomes the second item (ch) in each tuple where `.` matches any single character except a newline, and `()` captures that single character, so we can extract it cleanly without a character's surrounding quotes.
`'` matches a literal closing single quote.

Now for the loop, `password = ["?"] * 32` creates a list containing 32 question marks. We use a `?` as a placeholder to represent an index whose character we haven't found yet.

`for idx, ch in pairs:` iterates through the list of (idx, ch) tuples returned by `re.findall`, and unpacks each tuple into two loop variables: `idx, ch`.

In `password[int(idx)] = ch`: `int(idx)` converts the string into an integer so it can be a list index in Python. `password[idx] = ch` writes the `ch` directly into the index[], which overwrites the slot's "?".

`print("academy{" + "".join(password) + "}")` formats the password into the flag, and `"".join` converts the password into a string, where `""` is the separator, which means there are no whitespaces between the characters, and `.join()`, which is actually the one that combines the list's elements into a single string.

## 3. Learning

1. `charAt` is zero-indexed.
2. When a check is scattered over many lines, extract the data with a regex and rebuild it with a script instead of doing it manually.
3. Tuple unpacking is the use of loops to disperse a parent array into 2 variables.
