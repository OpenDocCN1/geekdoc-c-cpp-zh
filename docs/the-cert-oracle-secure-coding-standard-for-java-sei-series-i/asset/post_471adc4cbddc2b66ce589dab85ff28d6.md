
```
private volatile USCurrency currency;
// ...
public exampleClientCode() {
    Thread t1 = new Thread(new Runnable() {
        @Override public void run() {
            currency = USCurrency.Builder.newInstance().
                    setQuarters(1).setDimes(1).build();
        }
    });
    t1.start();

    Thread t2 = new Thread(new Runnable() {
        @Override public void run() {
            currency = USCurrency.Builder.newInstance().
                    setQuarters(2).setDimes(2).build();
        }
    });
    t2.start();
// ...
}
```

The Builder.newInstance() factory method is called with any required arguments to obtain a Builder instance. The optional parameters are set using the setter methods of the builder. The object construction concludes with the invocation of the build() method. This pattern makes the USCurrency class immutable and consequently thread-safe.

Note that the currency field cannot be declared final because it is assigned a new immutable object. It is, however, declared volatile in compliance with rule VNA01-J.

When input must be validated, ensure that the values are defensively copied prior to validation. (See rule OBJ06-J for more information.) The builder class also complies with rule OBJ08-J because it maintains a copy of the variables defined in the scope of the containing class. The private members within the nested class take precedence and, as a result, maintain encapsulation.

### Risk Assessment

Using method chaining in multithreaded environments without performing external locking can lead to nondeterministic behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| VNA04-J | low | probable | medium | P4 | L3 |

### Bibliography

- [API 2006]
- [Bloch 2008] Item 2. Consider a builder when faced with many constructor parameters

### VNA05-J. Ensure atomicity when reading and writing 64-bit values

The Java Language Specification allows 64-bit long and double values to be treated as two 32-bit values. For example, a 64-bit write operation could be performed as two separate 32-bit operations.

According to the Java Language Specification, §17.7, “Non-Atomic Treatment of double and long” [JLS 2005]:

This behavior is implementation specific; Java virtual machines are free to perform writes to long and double values atomically or in two parts. For the purposes of the Java programming language memory model, a single write to a non-volatile long or double value is treated as two separate writes: one to each 32-bit half. This can result in a situation where a thread sees the first 32 bits of a 64-bit value from one write, and the second 32 bits from another write.

This behavior can result in indeterminate values being read in code that is required to be thread-safe. Consequently, multithreaded programs must ensure atomicity when reading or writing 64-bit values.

### Noncompliant Code Example

In this noncompliant code example, if one thread repeatedly calls the assignValue() method and another thread repeatedly calls the printLong() method, the printLong() method could occasionally print a value of i that is neither zero nor the value of the j argument.

```
class LongContainer {
private long i = 0;

void assignValue(long j) {
i = j;
}

void printLong() {
    System.out.println("i = " + i);
}
```

A similar problem can occur when `i` is declared `double`.

### Compliant Solution (Volatile)

This compliant solution declares `i` volatile. Writes and reads of `long` and `double` volatile values are always atomic.

```
class LongContainer {
    private volatile long i = 0;

    void assignValue(long j) {
        i = j;
    }

    void printLong() {
        System.out.println("i = " + i);
    }
}
```

It is important to ensure that the argument to the `assignValue()` method is obtained from a volatile variable or obtained as the result of an atomic read. Otherwise, a read of the variable argument can itself expose a vulnerability.

The semantics of `volatile` explicitly exclude any guarantee of the atomicity of compound operations that involve read-modify-write sequences such as incrementing a value. See rule VNA02-J for more information.

### Exceptions

VNA05-EX0: If all reads and writes of 64-bit `long` and `double` values occur within a synchronized region, the atomicity of the read/write is guaranteed. This requires both that the value is exposed only through synchronized methods in the class and that the value is inaccessible from other code (whether directly or indirectly). For more information, see rule VNA02.

VNA05-EX1: This rule can be ignored for platforms that guarantee that 64-bit `long` and `double` values are read and written as atomic operations. Note, however, that such guarantees are not portable across different platforms.

### Risk Assessment

Failure to ensure the atomicity of operations involving 64-bit values in multithreaded applications can result in reading and writing indeterminate values. However, many JVMs read and write 64-bit values atomically even though the specification does not require them to.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA05-J | low | unlikely | medium | P2 | L3 |

**Automated Detection** Some static analysis tools are capable of detecting violations of this rule.

### Related Guidelines

**MITRE CWE** CWE-667. Improper Locking

### Bibliography

- [Goetz 2006a] 3.1.2, Non-atomic 64-Bit Operations
- [Goetz 2004c]
- [JLS 2005] §17.7, Non-atomic Treatment of double and long

## Locking (LCK)

### Rules

| Rule | Page |
| :--- | :--- |
| LCK001-J. Use private final lock objects to synchronize classes that may interact with untrusted code | 332 |
| LCK01-J. Do not synchronize on objects that may be reused | 339 |
| LCK02-J. Do not synchronize on the class object returned by getClass() | 343 |
| LCK03-J. Do not synchronize on the intrinsic locks of high-level concurrency objects | 347 |
| LCK04-J. Do not synchronize on a collection view if the backing collection is accessible | 348 |
| LCK05-J. Synchronize access to static fields that can be modified by untrusted code | 351 |
| LCK06-J. Do not use an instance lock to protect shared static data | 352 |
| LCK07-J. Avoid deadlock by requesting and releasing locks in the same order | 355 |
| LCK08-J. Ensure actively held locks are released on exceptional conditions | 365 |
| LCK09-J. Do not perform operations that can block while holding a lock | 370 |
| LCK10-J. Do not use incorrect forms of the double-checked locking idiom | 375 |
| LCK11-J. Avoid client-side locking when using classes that do not commit to their locking strategy | 381 |

### Risk Assessment Summary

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

### LCK00-J. Use private final lock objects to synchronize classes that may interact with untrusted code

There are two ways to synchronize access to shared mutable variables: method synchronization and block synchronization. Methods declared as synchronized and blocks that synchronize on the this reference both use the object's monitor (that is, its intrinsic lock). An attacker can manipulate the system to trigger contention and deadlock by obtaining and indefinitely holding the intrinsic lock of an accessible class, consequently causing a denial of service (DoS).

One technique for preventing this vulnerability is the private lock object idiom [Bloch 2001]. This idiom uses the intrinsic lock associated with the instance of a private final java.lang.Object declared within the class instead of the intrinsic lock of the object itself. This idiom requires the use of synchronized blocks within the class's methods rather than the use of synchronized methods. Lock contention between the class's methods and those of a hostile class becomes impossible because the hostile class cannot access the private final lock object.

Static methods and state also share this vulnerability. When a static method is declared synchronized, it acquires the intrinsic lock of the class object before any statements in its
