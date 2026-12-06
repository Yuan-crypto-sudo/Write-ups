# Vault Door 4 — Reverse Engineering [Medium]

> Flag: academy{jU5t_4_bUnCh_0f_bYt3s_2a84ec9f20}

### Details:

This vault uses ASCII encoding for the password.

Hints: use an ASCII table, and know the difference between octal, decimal, and hexadecimal.

### 1. Analysis

```java
import java.util.*;

class VaultDoor4 {
    public static void main(String args[]) {
        VaultDoor4 vaultDoor = new VaultDoor4();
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
        byte[] passBytes = password.getBytes();
        byte[] myBytes = {
            106 , 85  , 53  , 116 , 95  , 52  , 95  , 98  ,
            0x55, 0x6e, 0x43, 0x68, 0x5f, 0x30, 0x66, 0x5f,
            0142, 0131, 0164, 063 , 0163, 0137, 062 , 0141,
            '8' , '4' , 'e' , 'c' , '9' , 'f' , '2' , '0' ,
        };
        for (int i=0; i<32; i++) {
            if (passBytes[i] != myBytes[i]) {
                return false;
            }
        }
        return true;
    }
}
```

`byte[] passBytes = password.getBytes();` converts our string input `password` into raw bytes and stores them in each slot of the array `passBytes`. 

```java
byte[] myBytes = {
    106 , 85  , 53  , 116 , 95  , 52  , 95  , 98  ,
 0x55, 0x6e, 0x43, 0x68, 0x5f, 0x30, 0x66, 0x5f,
 0142, 0131, 0164, 063 , 0163, 0137, 062 , 0141,
 '8' , '4' , 'e' , 'c' , '9' , 'f' , '2' , '0' ,
};
```
The password is stored in a 32-byte array `myBytes`, and is evenly divided into 4 different ASCII formats such as decimal, hex, octal, and chars. We know this because the check compares each of my input's bytes `passBytes` to `myBytes` directly:

```java
if (passBytes[i] != myBytes[i]) {
    return false;
}
```

To find the actual password, first convert each byte of `myBytes` into an ASCII character and combine them into a string in the same order as `myBytes`.

### 2. Script and Explanation

```python
decimal = [106, 85, 53, 116, 95, 52, 95, 98]
hexa    = [0x55, 0x6e, 0x43, 0x68, 0x5f, 0x30, 0x66, 0x5f]
octal   = [0o142, 0o131, 0o164, 0o63, 0o163, 0o137, 0o62, 0o141]
chars   = "84ec9f20"

result = "".join(chr(n) for n in decimal + hexa + octal) + chars
print("\n" + str(len(result))   # 32
print("academy{" + result + "}")
```

Java's octal `0142` must be written `0o142` in Python.
My first answer was only 24 characters because I forgot the fourth row (already characters).
Checking `len(result)` against the loop bound (`i<32`) caught it.

### 3. Learning

1. Decimal, hex, and octal are just different ways of writing the same byte.
2. `chr()` turns a number into its ASCII character.
3. Always compare the length of my result to the loop bound in the code.
