completely initialized when its constructor finishes. A thread that can only see a reference to an object after that object has been completely initialized is guaranteed to see the correctly initialized values for that object's final fields." In other words, when a constructor executing in one thread initializes a final field to a known safe value, other threads are unable to see any preinitialized values of the object.

+   Initialized flag. This approach allows uninitialized or partially initialized objects to exist in a known failed state; such objects are commonly known as zombie objects. This solution is error prone because any access to such a class must first check whether or not the object has been correctly initialized. The following table summarizes these three approaches.

| Solution | Uninitialized values | Partially-initialized objects |
| :--- | :--- | :--- |
| Exception in constructor | prevents | does not prevent |
| Final field | prevents | prevents |
| Initialized flag | detects | detects |

# Noncompliant Code Example (Finalizer Attack)

This noncompliant code example, based on an example by Kabutz [Kabutz 2001], defines the constructor of the BankOperations class so that it performs SSN verification using the method performSSNVerification(). The implementation of the performSSNVerification() method assumes that an attacker does not know the correct SSN and trivially returns false.

```
public class BankOperations {
    public BankOperations() {
        if (!performSSNVerification()) {
            throw new SecurityException("Access Denied!");
        }
    }

    private boolean performSSNVerification() {
        // return false;
        // Returns true if data entered is valid, else false.
        // Assume that the attacker always enters an invalid SSN.
    }
}
```