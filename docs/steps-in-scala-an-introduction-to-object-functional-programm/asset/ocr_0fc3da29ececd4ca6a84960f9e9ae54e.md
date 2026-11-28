outputStream Again, if the underlying implementation permits it and this is not a folder, this method returns a java.io.OutputStream or None otherwise.

Note also that the equality method is crafted so that only VFiles of exactly the same class and with the same paths are considered equal. Under these two assumptions, it could have been written as

```
override def equals(any: Any) =
  any.asInstanceOf[AnyRef].getClass == this.getClass &&
  any.asInstanceOf[VFile[_]].path == this.path
```

# Question 9.1 Why use the cast AnyRef in the above use of asInstanceOf?

But this approach or the one in Figure 9.2, are just simple proposals. For example, with both, we are ruling out cases where subclasses might have to participate in the equality relation. The three most important properties that the equals contract should have are reflexivity, symmetry and transitivity. Properly implementing the required contract of equals, which according to Java also affects the implementation of hashCode, can be tricky but not impossible [59].

Now that we have defined our basic concepts, let us look a little more closely at the exact types of VFS and VFile:

```
trait VFile[T <: VFile[T]] { self: T => ... }
```

```
trait VFS[T <: VFile[T]]
```

First of all, the type of VFS is a consequence of the type of VFile. For example, we could not have written just VFile[T] for any T, since T has to be a subtype of any type a VFile has. On the other hand, the type of VFile is defined somewhat recursively. The actual expected type of a virtual file is the T parameter, as we can see from the declaration self: T =>, where this is constrained to have type T. As in the case of VFS, T is a subtype of VFile[T].

Let us sit back a little and think what we can do with such a kind of definition. How could we investigate such a case? Obviously, since ultimately a VFile will be represented by some concrete class, the type T will need to be fixed to something concrete too. So, we seek a known type ConcreteFile for a concrete VFile implementation with the following properties:

+   - it will satisfy the self: T constraint, and
+   - it will be a subtype of VFile.

As far as the first property is concerned, a concrete implementation class ConcreteFile obviously gives to this a type of the same name. So, up to now we