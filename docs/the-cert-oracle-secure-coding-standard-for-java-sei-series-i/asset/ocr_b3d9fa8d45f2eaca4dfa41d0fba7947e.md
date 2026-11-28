# Risk Assessment

Serialization of inner classes can introduce platform dependencies and can cause serialization of instances of the outer class.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SER05-J | medium | likely | medium | P12 | L1 |

# SER06-J. Make defensive copies of private mutable components during deserialization

Every serializable class that has private mutable instance variables must defensively copy them in the readObject() method. An attacker can tamper with the serialized form of such a class, appending extra references to the byte stream. When deserialized, this byte stream could allow the creation of a class instance whose internal variable references are controlled by the attacker. Consequently, the class instance can mutate and violate its class invariants.

This rule is an instance of rule OBJ06-J, which applies to constructors and to other methods that accept untrusted mutable arguments. This rule applies the same principle to deserialized mutable fields.

# Noncompliant Code Example

This noncompliant code example fails to defensively copy the mutable Date object date. An attacker might be able to create an instance of MutableSer whose date object contains a nefarious subclass of Date and whose methods can perform actions specified by an attacker. Any code that depends on the immutability of the subobject is vulnerable.

```
```java
class MutableSer implements Serializable {
    private static final Date epoch = new Date(0);
    private Date date = null; // Mutable component

    public MutableSer(Date d) {
        // Constructor performs defensive copying
        date = new Date(d.getTime());
    }

    private void readObject(ObjectInputStream ois)
        throws IOException, ClassNotFoundException {
        ois.defaultReadObject();
        // Perform validation if necessary
    }
}
```
```