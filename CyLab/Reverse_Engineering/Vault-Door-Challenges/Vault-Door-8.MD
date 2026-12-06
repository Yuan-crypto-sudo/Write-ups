# Vault Door 8 — Reverse Engineering [Hard]

> Flag: academy{s0m3_m0r3_b1t_sh1fTiNg_610868aba}

### Details:

The password is scrambled through a bit-switching program.
Hint: Draw a diagram to illustrate which bits are being switched in the scramble() method, then figure out a sequence of bit switches to undo it. You should be able to reuse the switchBits() method as is.

### 1. Analysis

```java
import java.util.*;
import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.security.*;

class VaultDoor8 {
    public static void main(String args[]) {
        Scanner b = new Scanner(System.in);
        System.out.print("Enter vault password: ");
        String c = b.next();
        String f = c.substring(8,c.length()-1);
        VaultDoor8 a = new VaultDoor8();
        if (a.checkPassword(f)) {
            System.out.println("Access granted."); 
        } else {
            System.out.println("Access denied!");
        }
    }

    public char[] scramble(String password) {
        /* Scramble a password by transposing pairs of bits. */
        char[] a = password.toCharArray();
        for (int b=0; b<a.length; b++) {
            char c = a[b];
            c = switchBits(c,1,2);
            c = switchBits(c,0,3); /* c = switchBits(c,14,3); c = switchBits(c, 2, 0); */ 
            c = switchBits(c,5,6);
            c = switchBits(c,4,7);
            c = switchBits(c,0,1); /* d = switchBits(d, 4, 5); e = switchBits(e, 5, 6); */
            c = switchBits(c,3,4);
            c = switchBits(c,2,5);
            c = switchBits(c,6,7);
            a[b] = c;
        }
        return a;
    }

    public char switchBits(char c, int p1, int p2) {/* Move the bit in position p1 to position p2,
        and move the bit that was in position p2 to position p1. Precondition: p1 < p2 */
        char mask1 = (char)(1 << p1);
        char mask2 = (char)(1 << p2);
        /* char mask3 = (char)(1<<p1<<p2); mask1++; mask1--; */
        char bit1 = (char)(c & mask1);
        char bit2 = (char)(c & mask2);
        /* System.out.println("bit1 " + Integer.toBinaryString(bit1));
        System.out.println("bit2 " + Integer.toBinaryString(bit2)); */
        char rest = (char)(c & ~(mask1 | mask2));
        char shift = (char)(p2 - p1);
        char result = (char)((bit1<<shift) | (bit2>>shift) | rest);
        return result;
    }

    public boolean checkPassword(String password) {
        char[] scrambled = scramble(password);
        char[] expected = {
            0xF4, 0xC0, 0x97, 0xF0, 0x77, 0x97, 0xC0, 0xE4, 0xF0, 0x77, 0xA4, 0xD0,
            0xC5, 0x77, 0xF4, 0x86, 0xD0, 0xA5, 0x45, 0x96, 0x27, 0xB5, 0x77, 0xE1,
            0xD0, 0xC0, 0xC2, 0xE1, 0xC2, 0x94, 0xA4, 0x94
        };
        return Arrays.equals(scrambled, expected);
    }
}
```

`checkPassword()` compares the bytes two arrays to each other `Arrays.equals(scrambled, expected)`, but before then, it first calls `scramble(password)` to manipulate the input, and stores its return value in `scrambled`.

The scramble method contains a set of 8-bit exchanges for each binary value of each character in the password. This scramble sequence should then be reversed by inverting the order.

```java
c = switchBits(c,1,2);
c = switchBits(c,0,3); 
c = switchBits(c,5,6);
c = switchBits(c,4,7);
c = switchBits(c,0,1); 
c = switchBits(c,3,4);
c = switchBits(c,2,5);
c = switchBits(c,6,7);
```

Then, the `switchBits()` method shall be reused, because according to the challenge's hint, and also because `switchBits` is like `XOR`; they are both self-inverse.

```java
char mask1 = (char)(1 << p1);
char mask2 = (char)(1 << p2);
char bit1 = (char)(c & mask1);
char bit2 = (char)(c & mask2);
char rest = (char)(c & ~(mask1 | mask2));
char shift = (char)(p2 - p1);
char result = (char)((bit1<<shift) | (bit2>>shift) | rest);
```

### 2. Script and Explanation

```python
expected = [
    0xF4, 0xC0, 0x97, 0xF0, 0x77, 0x97, 0xC0, 0xE4,
    0xF0, 0x77, 0xA4, 0xD0, 0xC5, 0x77, 0xF4, 0x86,
    0xD0, 0xA5, 0x45, 0x96, 0x27, 0xB5, 0x77, 0xE1,
    0xD0, 0xC0, 0xC2, 0xE1, 0xC2, 0x94, 0xA4, 0x94,
]

def switch_bits(value, p1, p2):

    #masks create an 8-bit binary with a 1 in the positions set
    mask1 = 1 << p1
    mask2 = 1 << p2 

    #extracts the 2 bits
    bit1 = value & mask1
    bit2 = value & mask2 

    #remove original bits
    rest = value & ~(mask1 | mask2) 

    #calculate distance between positions
    shift = p2 - p1 

    #move extracted bits
    bit1_shifted = bit1 << shift
    bit2_shifted = bit2 >> shift 

    #combine the bits
    result = bit1_shifted | bit2_shifted | rest 

    return result

    #reversed scramble sequence
def unscramble(value):
    reverse = [(6,7), (2,5), (3,4), (0,1), (4,7), (5,6), (0,3), (1,2)]

    #calls the switch_bit function and inputs the reversed_sequence algorithm
    for p1, p2 in reverse:
        value = switch_bits(value, p1, p2)

    return value

password = ""

#calls the scrambled array and value for each value.
for value in expected:

    #creates a list of int values of the unscrambled password
    original = unscramble(value)

    #converts list into string
    password += chr(original)

#prints the given format according to the main function checking password
print("academy{" + password +"}")
```

The script explainations are divided to each part above due to the lengthy writing.

### 3. Learning

1. Python stores the numerical values as integers. When you print a list directly, Python displays its integer elements in decimal notation, so you don't need to convert hexadecimal into decimal before converting it into binary. Python already understands 0xF4 as the integer 244. You can directly use: binary = format(0xF4, '08b').
2. Object.equal() compares 2 labels and returns true if both are the exact same instance in memory. On the other hand, Object.equals(arr,arr) actually looks inside both arrays and checks if their lengths match, and compares every element one by one.
