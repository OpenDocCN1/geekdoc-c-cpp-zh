# Risk Assessment Summary

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| LCK00-J | low | probable | medium | P4 | L3 |
| LCK01-J | medium | probable | medium | P8 | L2 |
| LCK02-J | medium | probable | medium | P8 | L2 |
| LCK03-J | medium | probable | medium | P8 | L2 |
| LCK04-J | low | probable | medium | P4 | L3 |
| LCK05-J | low | probable | medium | P4 | L3 |
| LCK06-J | medium | probable | medium | P8 | L2 |
| LCK07-J | low | likely | high | P3 | L3 |
| LCK08-J | low | likely | low | P9 | L2 |
| LCK09-J | low | probable | high | P2 | L3 |
| LCK10-J | low | probable | medium | P4 | L3 |
| LCK11-J | low | probable | medium | P4 | L3 |

# LCK00-J. Use private final lock objects to synchronize classes that may interact with untrusted code

There are two ways to synchronize access to shared mutable variables: method synchronization and block synchronization. Methods declared as synchronized and blocks that synchronize on the this reference both use the object's monitor (that is, its intrinsic lock). An attacker can manipulate the system to trigger contention and deadlock by obtaining and indefinitely holding the intrinsic lock of an accessible class, consequently causing a denial of service (DoS).

One technique for preventing this vulnerability is the private lock object idiom [Bloch 2001]. This idiom uses the intrinsic lock associated with the instance of a private final java.lang.Object declared within the class instead of the intrinsic lock of the object itself. This idiom requires the use of synchronized blocks within the class's methods rather than the use of synchronized methods. Lock contention between the class's methods and those of a hostile class becomes impossible because the hostile class cannot access the private final lock object.

Static methods and state also share this vulnerability. When a static method is declared synchronized, it acquires the intrinsic lock of the class object before any statements in its