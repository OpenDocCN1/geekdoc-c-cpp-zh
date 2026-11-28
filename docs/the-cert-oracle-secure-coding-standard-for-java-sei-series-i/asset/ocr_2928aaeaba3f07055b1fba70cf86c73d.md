necessary, any required cleanup data structures must be protected from concurrent access. See the JavaOne presentation by Hans J. Boehm [Boehm 2005] for additional information.

+   Use of locks or other synchronization-based mechanisms within a finalizer can cause deadlock or starvation. This possibility arises because neither the invocation order nor the specific executing thread or threads for finalizers can be guaranteed or controlled.

Because of these problems, finalizers must not be used in new classes.

# Noncompliant Code Example (Superclass finalizer())

Superclasses that use finalizers impose additional constraints on their extending classes. Consider an example from JDK 1.5 and earlier. The following noncompliant code example allocates a 16MB buffer used to back a Swing `JFrame` object. Although the `JFrame` API lacks `finalize()` methods, `JFrame` extends `AWT.Frame`, which does have a `finalize()` method. When a `MyFrame` object becomes unreachable, the garbage collector cannot reclaim the storage for the byte buffer because code in the inherited `finalize()` method might refer to it. Consequently, the byte buffer must persist *at least* until the inherited `finalize()` method for class `MyFrame` completes its execution and cannot be reclaimed until the following garbage-collection cycle.

```
class MyFrame extends JFrame {
 private byte[] buffer = new byte[16 * 1024 * 1024];
 // persists for at least two GC cycles
 }
```

# Compliant Solution (Superclass finalizer())

When a superclass defines a `finalize()` method, make sure to decouple the objects that can be immediately garbage-collected from those that must depend on the finalizer. This compliant solution ensures that the buffer can be reclaimed as soon as the object becomes unreachable.

```
class MyFrame {
 private JFrame frame;
 private byte[] buffer = new byte[16 * 1024 * 1024]; // now decoupled
 }
```