
### Noncompliant Code Example (Mutable Member Array)

In this noncompliant code example, the getDate() accessor method returns an array of Date objects. The method fails to make a defensive copy of the array before returning it. Because the array contains references to Date objects that are mutable, a shallow copy of the array is insufficient because an attacker can modify the Date objects in the array.

```
class MutableClass {
    private Date[] date;

    public MutableClass() {
        date = new Date[20];
        for (int i = 0; i < date.length; i++) {
            date[i] = new Date();
        }
    }

    public Date[] getDate() {
        return date; // or return date.clone()
    }
}
```

### Compliant Solution (Deep Copy)

This compliant solution creates a deep copy of the date array and returns the copy, thereby protecting both the date array and the individual Date objects.

```
class MutableClass {
    private Date[] date;

    public MutableClass() {
        date = new Date[20];
        for (int i = 0; i < date.length; i++) {
            date[i] = new Date();
        }
    }

    public Date[] getDate() {
        Date[] dates = new Date[date.length];
        for (int i = 0; i < date.length; i++) {
            dates[i] = (Date) date[i].clone();
        }
        return dates;
    }
}
```

### Noncompliant Code Example (Mutable Member Containing Immutable Objects)

In this noncompliant code example, class ReturnRef contains a private Hashtable instance field. The hash table stores immutable but sensitive data (for example, social security numbers [SSNs]). The getValues() method gives the caller access to the hash table by returning a reference to it. An untrusted caller can use this method to gain access to the hash table; as a result, hash table entries can be maliciously added, removed, or replaced. Furthermore, multiple threads can perform these modifications, providing ample opportunities for race conditions.

```java
class ReturnRef {
    // Internal state, may contain sensitive data
    private Hashtable<Integer,String> ht =
        new Hashtable<Integer,String>();

    private ReturnRef() {
        ht.put(1, "123-45-6666");
    }

    public Hashtable<Integer,String> getValues() {
        return ht;
    }

    public static void main(String[] args) {
        ReturnRef rr = new ReturnRef();
        // Prints sensitive data 123-45-6666
        Hashtable<Integer, String> ht1 = rr.getValues();
        // Untrusted caller can remove entries
        ht1.remove(1);
        // Now prints null, original entry is removed
        Hashtable<Integer, String> ht2 = rr.getValues();
    }
}
```

In returning a reference to the ht hash table, this example also hinders efficient garbage collection.

### Compliant Solution (Shallow Copy)

Make defensive copies of private internal mutable object state. For mutable fields that contain immutable data, a shallow copy is sufficient. Fields that refer to mutable data generally require a deep copy.

This compliant solution creates and returns a shallow copy of the hash table containing immutable SSNs. Consequently, the original hash table remains private, and any attempts to modify it are ineffective.

```
class ReturnRef {
  // ...
  private static Hashtable<Integer,String> getValues() {
    return (Hashtable<Integer, String>) ht.clone(); // shallow copy
  }
}

public static void main(String[] args) {
  ReturnRef rr = new ReturnRef();
  // Prints non-sensitive data
  Hashtable<Integer,String> ht1 = rr.getValues();
  // Untrusted caller can only modify copy
  ht1.remove(1);
  // Prints non-sensitive data
  Hashtable<Integer,String> ht2 = rr.getValues();
}
```

When a hash table contains references to mutable data such as Date objects, each of those objects must also be copied by using a copy constructor or method. For further details, refer to rules OBJ04-J and OBJ06-J.

Note that making deep copies of the keys of a hash table is unnecessary: shallow copying of the references suffices because a hash table's contract dictates that its keys must produce consistent results to the equals() and hashCode() methods. Mutable objects whose equals() or hashCode() method results may be modified are not suitable keys.

### Exceptions

OBJ05-EX0: When a method is called with only an unmodifiable view of an object, that method may freely use the unmodifiable view without defensive copying. This decision should be made early in the design of the API. Note that new callers of such methods must also expose only unmodifiable views.

### Risk Assessment

Returning references to internal object state (mutable or immutable) can render an application susceptible to information leaks and corruption of its objects' states, which consequently violates class invariants. Control flow can also be affected in some cases.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| OBJ05-J | high | probable | medium | P12 | L1 |

### Automated Detection

Sound automated detection is infeasible; heuristic checks could be useful.

### Related Vulnerabilities

Pugh [Pugh 2009] cites a vulnerability discovered by the Findbugs static analysis tool in the early betas of JDK 1.7 where the sun.security.x509.InvalidityDateExtension class returned a Date instance through a public accessor without creating defensive copies.

### Related Guidelines

| CERT C++ Secure Coding Standard | OOP35-CPP. Do not return references to private data. |
| MITRE CWE | CWE-375. Returning a mutable object to an untrusted caller |

### Bibliography

- [API 2006] Method clone()
- [Bloch 2008] Item 39. Make defensive copies when needed
- [Goetz 2006a] 3.2, Publication and Escape: Allowing Internal Mutable State to Escape
- [Gong 2003] 9.4, Private Object State and Object Immutability
- [Haggar 2000] Practical Java Praxis 64. Use clone for immutable objects when passing or receiving object references to mutable objects
- [Security 2006]

## OBJ06-J. Defensively copy mutable inputs and mutable internal components

A mutable input has the characteristic that its value may vary; that is, multiple accesses may see differing values. This characteristic enables potential attacks that exploit race conditions. For example, a time-of-check, time-of-use (TOCTOU) vulnerability may result when a field contains a value that passes validation and security checks but changes before use.

Returning references to an object's internal mutable components provides an attacker with the opportunity to corrupt the state of the object. Consequently, accessor methods must return defensive copies of internal mutable objects (see rule OBJ05-J for more information).

### Noncompliant Code Example

This noncompliant code example contains a TOCTOU vulnerability. Because cookie is a mutable input, an attacker can cause it to expire between the initial check (the hasExpired() call) and the actual use (the doLogic() call).

```
public final class MutableDemo {
    // java.net.HttpCookie is mutable
    public void useMutableInput(HttpCookie cookie) {
        if (cookie == null) {
            throw new NullPointerException();
        }

        // Check whether cookie has expired
        if (cookie.hasExpired()) {
            // Cookie is no longer valid,
            // handle condition by throwing an exception
        }

        // Cookie may have expired since time of check
        doLogic(cookie);
    }
}
```

### Compliant Solution

This compliant solution avoids the TOCTOU vulnerability by copying the mutable input and performing all operations on the copy. Consequently, an attacker’s changes to the mutable input cannot affect the copy. Acceptable techniques include using a copy constructor or implementing the java.lang.Cloneable interface and declaring a public clone method (for classes not declared final). In cases like HttpCookie where the mutable class is declared final—that is, it cannot provide an accessible copy method—perform a manual copy of the object state within the caller. See rule OBJ04-J for more information. Note that any input validation must be performed on the copy rather than on the original object.

```
public final class MutableDemo {
    // java.net.HttpCookie is mutable
    public void useMutableInput(HttpCookie cookie) {
        if (cookie == null) {
            throw new NullPointerException();
        }

        // Create copy
        cookie = (HttpCookie)cookie.clone();

        // Check whether cookie has expired
        if (cookie.hasExpired()) {
            // Cookie is no longer valid,
```
