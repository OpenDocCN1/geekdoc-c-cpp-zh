# Related Guidelines

CERT C Secure Coding Standard CON36-C. Do not perform operations that can block while holding a lock

# Bibliography

+   [API 2006] Class Object
+   [Grosso 2001] Chapter 10, Serialization
+   [JLS 2005] Chapter 17, Threads and Locks
+   [Rotem 2008] Fallacies of Distributed Computing Explained

# LCK10-J. Do not use incorrect forms of the double-checked locking idiom

Lazy initialization defers the construction of a member field or an object referred to by a member field until an instance is actually required rather than computing the field value or constructing the referenced object in the class's constructor. Lazy initialization helps to break harmful circularities in class and instance initialization. It also enables other optimizations [Bloch 2005a].

Lazy initialization uses either a class or an instance method, depending on whether the member object is static. The method checks whether the instance has already been created and, if not, creates it. When the instance already exists, the method simply returns the instance.

```
// Correct single threaded version using lazy initialization
final class Foo {
  private Helper helper = null;

  public Helper getHelper() {
    if (helper == null) {
      helper = new Helper();
    }
    return helper;
  } // ...
}
```

Lazy initialization must be synchronized in multithreaded applications to prevent multiple threads from creating extraneous instances of the member object: