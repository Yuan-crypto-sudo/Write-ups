# Vault Door 5 — Reverse Engineering [Medium]

> Flag: academy{c0nv3rt1ng_fr0m_ba5e_64_3cc8a9d6}

### Details:

The password goes through two encodings and is compared to a stored string.

### 1. Analysis

```java
import java.net.URLDecoder;
import java.util.*;

class VaultDoor5 {
    public static void main(String args[]) {
        VaultDoor5 vaultDoor = new VaultDoor5();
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

    public String base64Encode(byte[] input) {
        return Base64.getEncoder().encodeToString(input);
    }

    public String urlEncode(byte[] input) {
        StringBuffer buf = new StringBuffer();
        for (int i=0; i<input.length; i++) {
            buf.append(String.format("%%%2x", input[i]));
        }
        return buf.toString();
    }

    public boolean checkPassword(String password) {
        String urlEncoded = urlEncode(password.getBytes());
        String base64Encoded = base64Encode(urlEncoded.getBytes());
        String expected = "JTYzJTMwJTZlJTc2JTMzJTcyJTc0JTMxJTZlJTY3JTVm"
                        + "JTY2JTcyJTMwJTZkJTVmJTYyJTYxJTM1JTY1JTVmJTM2"
                        + "JTM0JTVmJTMzJTYzJTYzJTM4JTYxJTM5JTY0JTM2";
        return base64Encoded.equals(expected);
    }
}
```

 My input's bytes is first URL-encoded: `String urlEncoded = urlEncode(password.getBytes());`, then that result is base64-encoded: `String base64Encoded = base64Encode(urlEncoded.getBytes());`. `expected` is the final base64 string.

`urlEncode` writes every byte as `%` plus two hex digits (format `%%%2x`), even for letters.
For example, `c` becomes `%63`.

The stored string starts with `JTYz...`, which looks like base64. Decoding it gives `%63%30...`,
which confirms the URL-encoded layer inside.

The Java applies URL encoding, then Base64. To undo it, reverse the order: base64-decode first, then URL-decode.

### 2. Script and Explanation

```python
import base64
from urllib.parse import unquote

expected = ("JTYzJTMwJTZlJTc2JTMzJTcyJTc0JTMxJTZlJTY3JTVm"
            "JTY2JTcyJTMwJTZkJTVmJTYyJTYxJTM1JTY1JTVmJTM2"
            "JTM0JTVmJTMzJTYzJTYzJTM4JTYxJTM5JTY0JTM2")

step1 = base64.b64decode(expected).decode()
result = unquote(step1)

print("\n" + str(len(result))
print("academy{" + result + "}")
```

`import base64` imports Python's built-in Base64 decoder, `from urllib.parse import unquote` imports the URL percent-encoding decoder (%XX sequences).

`expected = ()` joins the adjacent string literals across multiple lines into a single Base64 string. 

`base64.b64decode(expected)` converts the Base64 into raw bytes. `.decode()` turns those bytes into a UTF-8/ASCII str such as `%63%30%6e`. 

`result = unquote(step1)` converts percent-encoded characters into normal characters. Afterwards, we print the result or the flag in its format.

### 3. Learning

1. With layered encodings, undo the latest layer first (reverse order).
2. `%XX` is one ASCII byte in hex.
3. Base64 strings are recognizable by their alphabet and usually start with patterns like `JT` when they hold `%` signs.
