
instead of URLs whenever possible. According to the Java API [API 2006] URI class documentation:

A URI may be either absolute or relative. A URI string is parsed according to the generic syntax without regard to the scheme, if any, that it specifies. No lookup of the host, if any, is performed, and no scheme-dependent stream handler is constructed.

This compliant solution uses a URI object instead of a URL. The filter appropriately blocks the website when presented with any string other than http://mailwebsite.com because the comparison fails.

```
public class Filter {
   public static void main(String[] args)
      throws MalformedURLException, URISyntaxException {
      final URI allowed = new URI("http://mailwebsite.com");
      if (!allowed.equals(new URI(args[0])) {
         throw new SecurityException("Access Denied");
      }
      // Else proceed
   }
}
```

Additionally, the URI class performs normalization (removing extraneous path segments like “.”) and relativization of paths [API 2006] and [Darwin 2004].

## Noncompliant Code Example (java.security.Key)

The method java.lang.Object.equals() by default is unable to compare composite objects such as cryptographic keys. Most Key classes lack an equals() implementation that would override Object's default implementation. In such cases, the components of the composite object must be compared individually to ensure correctness.

This noncompliant code example compares two keys using the equals() method. The comparison may return false even when the key instances represent the same logical key.

```
private static boolean keysEqual(Key key1, Key key2) {
   if (key1.equals(key2)) {
      return true;
   }
}
```

## Compliant Solution (java.security.Key)

This compliant solution uses the equals() method as a first test and then compares the encoded version of the keys to facilitate provider-independent behavior. For example, this code can determine whether a RSAPrivateKey and RSAPublicKeyCrtKey represent equivalent private keys [Sun 2006].

```
private static boolean keysEqual(Key key1, Key key2) {
    if (key1.equals(key2)) {
        return true;
    }

    if (Arrays.equals(key1.getEncoded(), key2.getEncoded())) {
        return true;
    }

    // More code for different types of keys here.
    // For example, the following code can check if
    // an RSAPrivateKey and an RSAPublicKeyCrtKey are equal:
    if ((key1 instanceof RSAPrivateKey) &&
        (key2 instanceof RSAPublicKey)) {
        if (((RSAKey)key1).getModulus().equals(
            ((RSAKey)key2).getModulus())) &&
            ((RSAPublicKey) key1).getPublicExponent().equals(
            (RSAPrivateKey) key2).getPrivateExponent())) {
            return true;
        }
    }
    return false;
}
```

## Exceptions

MET08-EX0: Requirements of this rule may be violated provided that the incompatible types are never compared. There are classes in the Java platform libraries (and elsewhere) that extend an instantiable class by adding a value component. For example, java.sql.Timestamp extends java.util.Date and adds a nanoseconds field. The equals() implementation for Timestamp violates symmetry and can cause erratic behavior when Timestamp and Date objects are used in the same collection or are otherwise intermixed [Bloch 2008].

## Risk Assessment

Violating the general contract when overriding the equals() method can lead to unexpected results.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| MET08-J | low | unlikely | medium | P2 | L3 |

## Related Guidelines

MITRE CWE CWE-697. Insufficient comparison

## Bibliography

- [API 2006] Method equals()
- [Bloch 2008] Item 8. Obey the general contract when overriding equals
- [Darwin 2004] 9.2, Overriding the equals() Method
- [Harold 1997] Chapter 3, Classes, Strings, and Arrays, The Object Class (Equality)
- [Sun 2006] Determining If Two Keys Are Equal (JCA Reference Guide)
- [TechTalk 2007] More Joy of Sets

## MET09-J. Classes that define an equals() method must also define a hashCode() method

Classes that override the Object.equals() method must also override the Object.hashCode() method. The java.lang.Object class requires that any two objects that compare equal using the equals() method must produce the same integer result when the hashCode() method is invoked on the objects [API 2006].

The equals() method is used to determine logical equivalence between object instances. Consequently, the hashCode() method must return the same value for all equivalent objects. Failure to follow this contract is a common source of defects.

## Noncompliant Code Example

This noncompliant code example associates credit card numbers with strings using a HashMap and subsequently attempts to retrieve the string value associated with a credit card number. The expected retrieved value is 4111111111111111; the actual retrieved value is null.

```
public final class CreditCard {
private final int number;

public CreditCard(int number) {
this.number = (short) number;
}

public boolean equals(Object o) {
    if (o == this) {
        return true;
    }
    if (!(o instanceof CreditCard)) {
        return false;
    }
    CreditCard cc = (CreditCard)o;
    return cc.number == number;
}

public static void main(String[] args) {
    Map<CreditCard, String> m = new HashMap<CreditCard, String>();
    m.put(new CreditCard(100), "4111111111111111");
    System.out.println(m.get(new CreditCard(100)));
}
```

The cause of this erroneous behavior is that the CreditCard class overrides the equals() method but fails to override the hashCode() method. Consequently, the default hashCode() method returns a different value for each object, even though the objects are logically equivalent; these differing values lead to examination of different hash buckets, which prevents the get() method from finding the intended value.

Note that by specifying the credit card number in main(), these code examples violate rule MSC03-J for the sake of brevity.

## Compliant Solution

This compliant solution overrides the hashCode() method so that it generates the same value for any two instances that are considered to be equal by the equals() method. Bloch discusses the recipe to generate such a hash function in detail [Bloch 2008].

```
public final class CreditCard {
    private final int number;

    public CreditCard(int number) {
        this.number = (short) number;
    }

    public boolean equals(Object o) {
        if (o == this) {
            return true;
        }
        if (!(o instanceof CreditCard)) {
            return false;
        }
        CreditCard cc = (CreditCard)o;
        return cc.number == number;
    }

    public int hashCode() {
        int result = 17;
        result = 31 * result + number;
        return result;
    }

    public static void main(String[] args) {
        Map<CreditCard, String> m = new HashMap<CreditCard, String>();
        m.put(new CreditCard(100), "4111111111111111");
        System.out.println(m.get(new CreditCard(100)));
    }
}
```

## Risk Assessment

Overriding the equals() method without overriding the hashCode() method can lead to unexpected results.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| MET09-J | low | unlikely | high | P1 | L3 |

**Automated Detection** Automated detection of classes that override only one of equals() and hashCode() is straightforward. Sound static determination that the implementations of equals() and hashCode() are mutually consistent is not feasible in the general case, although heuristic techniques may be useful.

## Related Guidelines

MITRE CWE CWE-581. Object model violation: Just one of equals and hashcode defined

## Bibliography

- [API 2006] Class Object
- [Bloch 2008] Item 9. Always override hashCode when you override equals

## MET10-J. Follow the general contract when implementing the compareTo() method

Choosing to implement the Comparable interface represents a commitment that the implementation of the compareTo() method adheres to the general usage contract for that method. Library classes such as TreeSet and TreeMap accept Comparable objects and use the associated compareTo() methods to sort the objects. However, a class that implements the compareTo() method in an unexpected way can cause undesirable results.

The general usage contract for compareTo() from Java SE 6 API [API 2006] (numbering added) states that

- 1. The implementor must ensure sgn(x.compareTo(y)) == -sgn(y.compareTo(x)) for all x and y. (This implies that x.compareTo(y) must throw an exception if y.compareTo(x) throws an exception.)
- 2. The implementor must also ensure that the relation is transitive: (x.compareTo(y) > 0 && y.compareTo(z) > 0) implies x.compareTo(z) > 0.
- 3. Finally, the implementor must ensure that x.compareTo(y) == 0 implies that sgn(x.compareTo(z)) == sgn(y.compareTo(z)) for all z.
- 4. It is strongly recommended, but not strictly required, that (x.compareTo(y) == 0) == x.equals(y). Generally speaking, any class that implements the Comparable interface and violates this condition should clearly indicate this fact. The recommended language is "Note: this class has a natural ordering that is inconsistent with equals."

In the foregoing description, the notation sgn(expression) designates the mathematical signum function, which is defined to return either -1, 0, or 1 depending on whether the value of the expression is negative, zero, or positive.

Implementations must never violate any of the first three conditions when implementing the compareTo() method. Implementations should conform to the fourth condition whenever possible.

## Noncompliant Code Example (Rock-Paper-Scissors)

This program implements the classic game of rock-paper-scissors, using the compareTo() operator to determine the winner of a game.

```
class GameEntry implements Comparable {
    public enum Roshambo {ROCK, PAPER, SCISSORS}
    private Roshambo value;
    public GameEntry(Roshambo value) {
```
