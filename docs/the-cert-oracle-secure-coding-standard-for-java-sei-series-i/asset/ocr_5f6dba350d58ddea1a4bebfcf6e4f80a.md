Compliance with rules ERR00-J and ERR03-J can help to ensure that fields are appropriately initialized in catch blocks. A developer who explicitly initializes the variable to null is more likely to document this behavior so that other programmers or clients include the appropriate null reference checks where required. Moreover, this guarantees initialization safety in a multithreaded scenario.

# Compliant Solution (Final)

This compliant solution declares the partially initialized class final so that it cannot be extended.

```
public final class BankOperations {
// ...
}
```

# Compliant Solution (Final finalize())

If the class itself cannot be declared final, it can still thwart the finalizer attack by declaring its own finalize() method and making it final.

```
public class BankOperations {
public final void finalize() {
// do nothing
}
}
```

This solution is allowed under exception MET12-EX1, which permits a class to use an empty final finalizer to prevent a finalizer attack.

# Compliant Solution (Java SE 6, Public and Private Constructors)

This compliant solution applies to Java SE 6 and later versions, where a finalizer is prevented from being executed when an exception is thrown before the java.lang.Object constructor exits [SCG 2009].

In the public constructor, the result of the method call performSSNVerification() is passed as an argument to the private constructor. Also, the performSSNVerification() method throws an exception rather than returning false if the security check fails.