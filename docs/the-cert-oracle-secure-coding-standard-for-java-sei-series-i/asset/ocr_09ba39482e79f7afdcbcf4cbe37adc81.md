# Noncompliant Code Example (BigInteger)

This noncompliant code example uses the java.math.BigInteger class. This class is nonfinal and consequently extensible. This can be a problem when operating on an instance of BigInteger that was obtained from an untrusted client. For example, a malicious client could construct a spurious mutable BigInteger instance by overriding BigInteger’s member functions [Bloch 2008].

The following code example demonstrates such an attack.

```
BigInteger msg = new BigInteger("123");
msg = msg.modPow(exp, m); // Always returns 1

// Malicious subclassing of class java.math.BigInteger
class BigInteger extends java.math.BigInteger {
    private int value;

    public BigInteger(String str) {
        super(str);
        value = Integer.parseInt(str);
    }

    public void setValue(int value) {
        this.value = value;
    }

    @Override public java.math.BigInteger modPow(
        java.math.BigInteger exponent, java.math.BigInteger m) {
        this.value = ((int) (Math.pow(this.doubleValue(),
            exponent.doubleValue()))) % m.intValue();
        return this;
    }
}
```

This malicious BigInteger class is clearly mutable because of the setValue() method. Furthermore, the modPow() method is subject to precision loss. (See rules NUM00-J, NUM08-J, NUM12-J, and NUM13-J for more information.) Any code that receives an object of this class and assumes that the object is immutable will behave unexpectedly. This is particularly important because the BigInteger.modPow() method has several useful cryptographic applications.

# Noncompliant Code Example (Security Manager)

This noncompliant code example installs a security manager check in the constructor of the BigInteger class. The security manager denies access when it detects that a subclass