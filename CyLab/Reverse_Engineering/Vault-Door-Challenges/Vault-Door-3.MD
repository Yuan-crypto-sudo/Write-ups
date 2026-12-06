# Vault Door 3 — Reverse Engineering [Medium]

> Flag: academy{jU5t_a_s1mpl3_an4gr4m_4_u_2be258}

### Details:

The source code appears to use 4 for loops to shuffle the password,

### 1. Analysis

```java
import java.util.*;

class VaultDoor3 {
    public static void main(String args[]) {
        VaultDoor3 vaultDoor = new VaultDoor3();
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
        char[] buffer = new char[32];
        int i;
        for (i=0; i<8; i++) {
            buffer[i] = password.charAt(i);
        }
        for (; i<16; i++) {
            buffer[i] = password.charAt(23-i);
        }
        for (; i<32; i+=2) {
            buffer[i] = password.charAt(46-i);
        }
        for (i=31; i>=17; i-=2) {
            buffer[i] = password.charAt(i);
        }
        String s = new String(buffer);
        return s.equals("jU5t_a_sna_3lpm15ge42_u_4_mbr248");
    }
}
```

The `checkPassword()` first checks if the user's input string fits the length of the flag, `32`.
If it does fit the length, it then proceeds to create an empty char array called `buffer`, and declares int `i` to be used for incrementation for the following loops.

But first, let's skip past the loops and understand how it checks our input in the bottom part. after the loops shuffle our input, `buffer[]` converts into the string `s`. It then checks if it is equal to a hardcoded string `"jU5t_a_sna_3lpm15ge42_u_4_mbr248"`. So we just have to reverse engineer this hardcoded string back to the loops to find the flag.

So let's first understand the code and how we can reuse it, and how we don't actually have to reverse the loops themselves.

```java
for (i=0; i<8; i++) {
            buffer[i] = password.charAt(i);
        }
```
Loop 1 copies the first 8 characters into `buffer`.


```java
for (; i<16; i++) {
            buffer[i] = password.charAt(23-i);
        }
```
Loop 2 copies the `password`'s difference into the subtrahend's index for the `buffer`.


```java
for (; i<32; i+=2) {
            buffer[i] = password.charAt(46-i);
        }
```
Loop 3 is similar to loop 2 in the sense that they both copy initially from the `password`'s higher index to the `buffer`'s lower index. However, loop 3 skips by 2, so there would be empty single indexes in between.


```java
for (i=31; i>=17; i-=2) {
            buffer[i] = password.charAt(i);
        }
```
Loop 4 starts from the `password`'s last character and copies by 2s to fill the slots skipped by loop 3.

Now, the trick to reverse this system is to just exchange the positions of the initial user input and the hardcoded string. So, the hardcoded string will now be the one to process through these shuffles. 

Why? Because shuffle only shuffles in 2 forms: The original and the shuffled. So, by reusing the loops and using the hard-coded string as input, we can find its inverse or the flag. We know it restores the original string because every index mapping in the shuffle is self-inverting and does not alter the other loops' changes.

### 2. Script and Explanation

```python
target = "jU5t_a_sna_3lpm15ge42_u_4_mbr248"
password = ["?"] * 32

for i in range(0, 8):
    password[i] = target[i]

for i in range(8, 16):
    password[i] = target[23 - i]

for i in range(16, 32, 2):
    password[] = target[46 - i]

for i in range(31, 16, -2):
    password[i] = target[i]

print("academy{" + "".join(password) + "}")

```

We assigned the hardcoded string to a string, declared an array `password` with 32 empty slots, and reused the loops.


### 3. Learning

1. A scramble that only moves characters can be undone.
2. Instead of automatically reversing the shuffle algorithm, replay the loops and record where each character came from, because it might be reusable.
3. Checking that no `?` remains and that the length is 32 catches mistakes.
