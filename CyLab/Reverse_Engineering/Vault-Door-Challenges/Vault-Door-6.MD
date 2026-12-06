# Vault Door 6 — Reverse Engineering [Medium]

> Flag: academy{n0t_mUcH_h4rD3r_tH4n_x0r_0cb705e}

### Details:

This vault uses an XOR encryption scheme.
Hint: if X ^ Y = Z, then Z ^ Y = X.

### 1. Analysis

```java
import java.util.*;

class VaultDoor6 {
    public static void main(String args[]) {
        VaultDoor6 vaultDoor = new VaultDoor6();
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
        if (password.length() != 32) {
            return false;
        }
        byte[] passBytes = password.getBytes();
        byte[] myBytes = {
            0x3b, 0x65, 0x21, 0xa , 0x38, 0x0 , 0x36, 0x1d,
            0xa , 0x3d, 0x61, 0x27, 0x11, 0x66, 0x27, 0xa ,
            0x21, 0x1d, 0x61, 0x3b, 0xa , 0x2d, 0x65, 0x27,
            0xa , 0x65, 0x36, 0x37, 0x62, 0x65, 0x60, 0x30,
        };
        for (int i=0; i<32; i++) {
            if (((passBytes[i] ^ 0x55) - myBytes[i]) != 0) {
                return false;
            }
        }
        return true;
    }
}   
```

`CheckPassword()` first checks if the password is 32 characters, then uses the for loop and if statement to compare each byte, after XOR, to a stored array `myBytes`:
`if (((passBytes[i] ^ 0x55) - myBytes[i]) != 0) return false;`. Subtracting and comparing to 0 is the same as `(passBytes[i] ^ 0x55) == myBytes[i]`.
The key is one constant value `0x55`, for every byte.

32 bytes in hex (`0x3b, 0x65, 0x21, 0xa, ...`).
Values like `0xa` are just `0x0a` without the leading zero.
All values are below `0x80`, so nothing is negative.

According to the alegbaraic expression from the Hint: XOR undoes itself, so we just have to XOR the stored bytes with the same key to get the password back.

### 2. Script and Explanation

```python
my_bytes = [
    0x3b, 0x65, 0x21, 0xa , 0x38, 0x0 , 0x36, 0x1d,
    0xa , 0x3d, 0x61, 0x27, 0x11, 0x66, 0x27, 0xa ,
    0x21, 0x1d, 0x61, 0x3b, 0xa , 0x2d, 0x65, 0x27,
    0xa , 0x65, 0x36, 0x37, 0x62, 0x65, 0x60, 0x30,
]
key = 0x55

result = "".join(chr(b ^ key) for b in my_bytes)
print("\n" + str(len(result)) 
print("academy{" + result + "}")
```

There is nothing new in this python script, besides the bit operator XOR `b ^ key` being incorporated in the loop is XOR each byte of `my_bytes` and revert them backt o their original values.

### 3. Learning

1. XOR is its own inverse: if `a ^ k = b`, then `b ^ k = a`.
2. A loop like `buf[i] ^= key` in a decompiler means: run the same loop over the stored data (same as buf[i] = buf[i] ^ key).
3. In Java, byte is a signed 8-bit integer, which means its range is -128 to 127, not 0 to 255, values from 0x80 (-128) up to 0xff (-1) wrap around into negative numbers when stored in a Java byte.
