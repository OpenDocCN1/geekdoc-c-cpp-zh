without the requisite permissions is attempting to instantiate the superclass [SCG 2009]. It also compares class types, in compliance with rule OBJ09-J.

```
```java
public class BigInteger {
    public BigInteger(String str) {
        // java.lang.Object.getClass(), which is final
        Class c = getClass();
        // Confirm class type
        if (c != java.math.BigInteger.class) {
            // Check the permission needed to subclass BigInteger
            // throws a security exception if not allowed
            securityManagerCheck();
        }
        // ...
    }
}
```
```

Unfortunately, throwing an exception from the constructor of a non-final class is insecure because it allows a finalizer attack. (See rule OBJ11-J.)

# Compliant Solution (Final)

This compliant solution prevents creation of malicious subclasses by declaring the immutable BigInteger class to be final. Although this solution would be appropriate for locally maintained code, it cannot be used in the case of java.math.BigInteger because it would require changing the Java SE API, which has already been published and must remain compatible with previous versions.

```
```java
final class BigInteger {
    // ...
}
```
```

# Compliant Solution (Class Sanitization)

The instances of nonfinal classes obtained from untrusted sources must be used with care because their methods might be overridden by malicious methods. This potential vulnerability can be mitigated by making defensive copies of the acquired instances prior to use. This compliant solution demonstrates this technique for a BigInteger argument [Bloch 2008].