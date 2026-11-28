
| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| MET11-J | low | probable | high | P2 | L3 |

### Automated Detection

Some available static analysis tools can detect instances where the compareTo() method reads from a nonconstant field. If the nonconstant field were modified, the value of compareTo() might change, which could break program invariants.

## Bibliography

- [API 2006] java.util.Interface Set<E> and java.util.Interface Map<K,V>

## MET12-J. Do not use finalizers

The garbage collector invokes object finalizer methods after it determines that the object is unreachable but before it reclaims the object's storage. Execution of the finalizer provides an opportunity to release resources such as open streams, files, and network connections that might not otherwise be released automatically through the normal action of the garbage collector.

A sufficient number of problems are associated with finalizers to restrict their use to exceptional conditions:

- There is no fixed time at which finalizers must be executed because this depends on the JVM. The only guarantee is that any finalizer method that executes will do so sometime after the associated object has become unreachable (detected during the first cycle of garbage collection) and sometime before the garbage collector reclaims the associated object's storage (during the garbage collector's second cycle). Execution of an object's finalizer may be delayed for an arbitrarily long time after the object becomes unreachable. Consequently, invoking time-critical functionality such as closing file handles in an object's finalize() method is problematic.

- The JVM may terminate without invoking the finalizer on some or all unreachable objects. Consequently, attempts to update critical persistent state from finalizer methods can fail without warning. Similarly, Java lacks any guarantee that finalizers will execute on process termination. Methods such as System.gc(), System.runFinalization(), System.runFinalizersOnExit(), and Runtime.runFinalizersOnExit() either lack such guarantees or have been deprecated because of lack of safety and potential for deadlock.

- According to the Java Language Specification, §12.6.2, “Finalizer Invocations Are Not Ordered” [JLS 2005]:

The Java programming language imposes no ordering on finalize() method calls. Finalizers [of different objects] may be called in any order, or even concurrently.

One consequence is that slow-running finalizers can delay execution of other finalizers in the queue. Further, the lack of guaranteed ordering can lead to substantial difficulty in maintaining desired program invariants.

- Uncaught exceptions thrown during finalization are ignored. When an exception thrown in a finalizer propagates beyond the finalize() method, the process itself immediately stops and consequently fails to accomplish its sole purpose. This termination of the finalization process may or may not prevent all subsequent finalization from executing. The Java Language Specification fails to define this behavior, leaving it to the individual implementations.

- Coding errors that result in memory leaks can cause objects to incorrectly remain reachable; consequently, their finalizers are never invoked.

- A programmer can unintentionally resurrect an object's reference in the finalize() method. When this occurs, the garbage collector must determine yet again whether the object is free to be deallocated. Further, because the finalize() method has executed once, the garbage collector cannot invoke it a second time.

- Garbage collection usually depends on memory availability and usage rather than on the scarcity of some other particular resource. Consequently, when memory is readily available, a scarce resource may be exhausted in spite of the presence of a finalizer that could release the scarce resource if it were executed. See rules FIO04-J and TPS00-J for more details on handling scarce resources correctly.

- It is a common myth that finalizers aid garbage collection. On the contrary, they increase garbage-collection time and introduce space overheads. Finalizers interfere with the operation of modern generational garbage collectors by extending the lifetimes of many objects. Incorrectly programmed finalizers could also attempt to finalize reachable objects, which is always counterproductive and can violate program invariants.

- Use of finalizers can introduce synchronization issues even when the remainder of the program is single-threaded. The finalize() methods are invoked by the garbage collector from one or more threads of its choice; these threads are typically distinct from the main() thread, although this property is not guaranteed. When a finalizer is necessary, any required cleanup data structures must be protected from concurrent access. See the JavaOne presentation by Hans J. Boehm [Boehm 2005] for additional information.

- Use of locks or other synchronization-based mechanisms within a finalizer can cause deadlock or starvation. This possibility arises because neither the invocation order nor the specific executing thread or threads for finalizers can be guaranteed or controlled.

Because of these problems, finalizers must not be used in new classes.

### Noncompliant Code Example (Superclass finalizer())

Superclasses that use finalizers impose additional constraints on their extending classes. Consider an example from JDK 1.5 and earlier. The following noncompliant code example allocates a 16MB buffer used to back a Swing `JFrame` object. Although the `JFrame` API lacks `finalize()` methods, `JFrame` extends `AWT.Frame`, which does have a `finalize()` method. When a `MyFrame` object becomes unreachable, the garbage collector cannot reclaim the storage for the byte buffer because code in the inherited `finalize()` method might refer to it. Consequently, the byte buffer must persist *at least* until the inherited `finalize()` method for class `MyFrame` completes its execution and cannot be reclaimed until the following garbage-collection cycle.

```
class MyFrame extends JFrame {
 private byte[] buffer = new byte[16 * 1024 * 1024];
 // persists for at least two GC cycles
 }
```

### Compliant Solution (Superclass finalizer())

When a superclass defines a `finalize()` method, make sure to decouple the objects that can be immediately garbage-collected from those that must depend on the finalizer. This compliant solution ensures that the buffer can be reclaimed as soon as the object becomes unreachable.

```
class MyFrame {
 private JFrame frame;
 private byte[] buffer = new byte[16 * 1024 * 1024]; // now decoupled
 }
```

### Noncompliant Code Example (System.runFinalizersOnExit())

This noncompliant code example uses the System.runFinalizersOnExit() method to simulate a garbage-collection run. Note that this method is deprecated because of thread-safety issues; see rule MET02-J.

According to the Java API [API 2006] class System, runFinalizersOnExit() method documentation:

Enable or disable finalization on exit; doing so specifies that the finalizers of all objects that have finalizers that have not yet been automatically invoked are to be run before the Java runtime exits. By default, finalization on exit is disabled.

The class SubClass overrides the protected finalize() method and performs cleanup activities. Suspiciously, it calls super.finalize() to make sure its superclass is also finalized. The unsuspecting BaseClass calls the doLogic() method, which happens to be overridden in the SubClass. This resurrects a reference to SubClass that not only prevents it from being garbage-collected but also prevents it from calling its finalizer to close new resources that may have been allocated by the called method. As detailed in rule MET05-J, if the subclass's finalizer has terminated key resources, invoking its methods from the super-class might result in the observation of key object in an inconsistent state. In some cases, this can result in a NullPointerException.

```
class BaseClass {
    protected void finalize() throws Throwable {
        System.out.println("Superclass finalize!");
        doLogic();
    }
}

public void doLogic() throws Throwable {
    System.out.println("This is super-class!");
}

class SubClass extends BaseClass {
    private Date d; // mutable instance field

    protected SubClass() {
        d = new Date();
    }

    protected void finalize() throws Throwable {
        System.out.println("Subclass finalize!");
        try {
```
