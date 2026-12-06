# Vault Door 7 — Reverse Engineering [Hard]

> Flag: academy{A_b1t_0f_b1t_sh1fTiNg_8b5aaa66d1}

### Details:

This vault uses bit shifts to convert a password string into an array of integers.
Hints: use a decimal/hex converter and an ASCII table.

### 1. Analysis

```java
import java.util.*;
import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.security.*;

class VaultDoor7 {
    public static void main(String args[]) {
        VaultDoor7 vaultDoor = new VaultDoor7();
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

    public int[] passwordToIntArray(String hex) {
        int[] x = new int[8];
        byte[] hexBytes = hex.getBytes();
        for (int i=0; i<8; i++) {
            x[i] = hexBytes[i*4]   << 24
                 | hexBytes[i*4+1] << 16
                 | hexBytes[i*4+2] << 8
                 | hexBytes[i*4+3];
        }
        return x;
    }

    public boolean checkPassword(String password) {
        if (password.length() != 32) {
            return false;
        }
        int[] x = passwordToIntArray(password);
        return x[0] == 1096770097
            && x[1] == 1952395366
            && x[2] == 1600270708
            && x[3] == 1601398833
            && x[4] == 1716808014
            && x[5] == 1734293602
            && x[6] == 895574369
            && x[7] == 909534257;
    }
}
```

`passwordToIntArray()` packs every 4 characters into one 32-bit integer through all 32 input characters, producing 8 integers. `checkPassword` compares those 8 integers to stored values (`x[0] == 1096770097`, ...).

```java
x[i] = hexBytes[i*4]   << 24
     | hexBytes[i*4+1] << 16
     | hexBytes[i*4+2] << 8
     | hexBytes[i*4+3];
```

Each character is one byte. The shifts move the 1st character into the top or the fourth byte, the 2nd into the next, until the fourth character is moved into first byte, and `|` glues them together into one 32-bit integer `x[i]`.

Reversing each integer would look as follows:
`hex(1096770097) = 0x415f6231  ->  41 5f 62 31  ->  A _ b 1`

### 3. Script and Explanation

```python
nums = [1096770097, 1952395366, 1600270708, 1601398833,
        1716808014, 1734293602, 895574369, 909534257]

result = ""
for n in nums:
    for shift in (24, 16, 8, 0):
        result += chr((n >> shift) & 0xFF)

print("\n" + str(len(result))
print("academy{" + result + "}")
```

To reverse the packing, I extracted each byte using a loop of the given shifts and back into their respective places in an 8-bit format and a mask `0xFF` to turn the remaining binaries in the upper bytes to 0 and only preserve the lowest byte:

### 4. Learning

1. Packing is `(a << 24) | (b << 16) | (c << 8) | d`, and unpacking is `(n >> shift) & 0xFF`.
2. Two hex digits are exactly one byte, so hex is the natural way to read packed data, and we can use a loop or nested loop to unpack combined values.
