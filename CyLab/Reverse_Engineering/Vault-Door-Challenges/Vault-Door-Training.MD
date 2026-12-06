# Vault Door Training — Reverse Engineering [EASY]

Flag: academy{w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf}

### Details

The challenge provided me with only one source code java file.
The task is to just read the code, find the raw flag, and find its official format.

### 1. Analysis



```java
import java.util.*;

class VaultDoorTraining {
    public static void main(String args[]) {
        VaultDoorTraining vaultDoor = new VaultDoorTraining();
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
        return password.equals("w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf");
    }
}
```

The source code comprises 2 functions: `main()` and `checkPassword()`.

`vaultDoor` is an object created from the `VaultDoorTraining` class, which enables us to call non-static methods such as `checkPassword()`.

`scanner` is a scanner created that reads from standard input (System.in).
`scanner.next()` reads the next whitespace-delimited token entered by the user and stores it in a string variable `userInput`.

`.substring()` extracts characters from the string `userInput` with exclusions such as `"academy{".length()`, which is the first 8 characters of the string, and `userInput.length()-1`, which is the last character of the string. It then stores it in the string `input`.

It then proceeds with an if-else statement that calls the boolean function `checkPassword()` and passes the input string to it.

The function then accepts the argument into its local string `password` and returns a boolean expression after it uses `.equals()` to compare the password to a hardcoded string `"w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf"`.

After returning to `main`, if the bool is true, access is granted, else, it’s denied.

### 2. Script and Explanation

```bash
python3 -c 'print("academy{" + "w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf" + "}")'
```

Although a script was unnecessary to find the flag, I still wanted to practice with scripts, and the one above is what I researched online for the flag to be returned in the format it's intended.

### 3. Learning

1. Hardcoded secrets in source code are the easiest bug to find.
2. Read the code around the check, not just the check.
3. I learned to use a simple Python script to save the flag.
4. A whitespace-delimited token is a contiguous sequence of characters separated from other text by whitespace characters.
