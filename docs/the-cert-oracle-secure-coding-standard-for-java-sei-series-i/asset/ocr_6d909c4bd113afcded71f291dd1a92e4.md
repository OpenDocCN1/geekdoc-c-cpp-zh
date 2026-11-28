```
this.initialized = true; // object construction successful
}

private boolean performSSNVerification() {
    return false;
}

public void greet() {
    if (this.initialized) {
        throw new SecurityException("Access Denied!");
    }

    System.out.println(
        "Welcome user! You may now use all the features.");
}

```

The initialized flag prevents any attempt to access the object's methods if the object is not fully constructed. Because each method must check the initialized flag to detect a partially constructed object, this solution imposes a speed penalty on the program. It is also harder to maintain because it is easy for a maintainer to add a method that fails to check the initialized flag.

According to Charlie Lai [Lai 2008]:

If an object is only partially initialized, its internal fields likely contain safe default values such as null. Even in an untrusted environment, such an object is unlikely to be useful to an attacker. If the developer deems the partially initialized object state secure, then the developer doesn't have to pollute the class with the flag. The flag is necessary only when such a state isn't secure or when accessible methods in the class perform sensitive operations without referencing any internal field.

# Noncompliant Code Example (Static Variable)

This noncompliant code example uses a nonfinal static variable. The Java Language Specification does not mandate complete initialization and safe publication even though a static initializer has been used. Note that in the event of an exception during initialization, the variable can be incorrectly initialized.

```
class Trade {
    private static Stock s;
    static {
        try {
            s = new Stock();
        } catch (IOException e) {

```