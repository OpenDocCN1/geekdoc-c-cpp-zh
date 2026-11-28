# LCK02-J. Do not synchronize on the class object returned by getClass()

Synchronizing on the return value of the `Object.getClass()` method can lead to unexpected behavior. Whenever the implementing class is subclassed, the subclass locks on the subclass's type. The `Class` object of the subclass is entirely distinct from the `Class` object of the parent class.

> > According to the Java Language Specification, §4.3.2, “The Class Object” [JLS 2005]:
> > A class method that is declared `synchronized` synchronizes on the lock associated with the `Class` object of the class.

Programmers who interpret this to mean that a subclass using `getClass()` will synchronize on the `Class` object of the base class are incorrect. The subclass will actually lock on its own `Class` object, which may or may not be what the programmer intended. Consequently, programs must not synchronize on the class object returned by `getClass()`.

The programmer's actual intent should be clearly documented or annotated. Note that when a subclass fails to override an accessible noncompliant superclass's method, it inherits the method, which may lead to the false conclusion that the superclass's intrinsic lock is available in the subclass.

When synchronizing on a class literal, the corresponding lock object should be inaccessible to untrusted code. Callers from other packages cannot access class objects that are package-private; consequently, synchronizing on the intrinsic lock object of such classes is permitted. For more information, see rule LCK00-J.

# ## Noncompliant Code Example (`getClass()` Lock Object)

In this noncompliant code example, the `parse()` method of the `Base` class parses a date and synchronizes on the class object returned by `getClass()`. The `Derived` class also inherits the `parse()` method. However, this inherited method synchronizes on `Derived`'s class object because the inherited `parse()` method's invocation of `getClass()` is really an invocation of `this.getClass()`, and the `this` argument is a reference to the instance of the `Derived` class.

The `Derived` class also adds a `doSomethingAndParse()` method that locks on the class object of the `Base` class because the developer misconstrued that the `parse()` method in `Base` always obtains a lock on the `Base` class object, and `doSomethingAndParse()` must follow the same locking policy. Consequently, the `Derived` class has two different locking strategies and fails to be thread-safe.