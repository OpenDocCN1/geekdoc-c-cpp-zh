# TABLE 19-1 Common Web Attacks

| Attack | Description |
| :--- | :--- |
| Cross-site scripting (XSS) | The attacker exploits user input blindly echoed to the page to add malicious behavior to the page such as capturing sensitive data. |
| Denial of service (DoS) | The attacker floods the network with fake requests, overloading the system and blocking regular traffic. |
| Eavesdropping | The attacker uses a sniffer to read unencrypted network packets as they are transported on the network. |
| Hidden-field tampering | The attacker compromises unchecked (and trusted) hidden fields stuffed with sensitive data. |
| One-click | Malicious HTTP posts are sent via script. |
| Session hijacking | The attacker guesses or steals a valid session ID and connects over another user's session. |
| SQL injection | The attacker inserts malicious input that the code blissfully concatenates to form dangerous SQL commands. |

The bottom line is that whenever you insert any sort of user input into the browser's markup, you potentially expose yourself to a code-injection attack (that is, any variations of SQL injection and XSS). In addition, sensitive data should never be sent across the wire (let alone as clear text) and must be stored safely on the server.

If there's a way to write a bulletproof and tamper-resistant application, it can consist only of the combination of the following aspects:

+   Coding practices Data validation, type and buffer-length checking, and antitampering measures

+   Data access strategies Using roles to ensure the weakest possible account is used on the server to limit server resource access, and using stored procedures or, at least, parameterized commands

+   Effective storage and administration No sending of critical data down to the client, using hashed values to detect manipulation, authenticating users and protecting identities, and applying rigorous policies for passwords

As you can see from this list, a secure application can result only from the combined efforts of developers, architects, and administrators. Don't imagine that you can get it right otherwise.