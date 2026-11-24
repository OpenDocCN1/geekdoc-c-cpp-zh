![](bbox=[0.285, 0.105, 0.765, 0.215])

figure 3.15 The need for unlimited extent. When function plus-x is called in Example 3.32, it returns (left side of the figure) a closure containing an anonymous function. The referencing environment of that function encompasses both plus-x and main—including the local variables of plus-itself. When the anonymous function is subsequently called (right side of the figure), it must be able to access variables in the closure's environment—in particular, the x inside plus-x—despite the fact that plus-x is no longer active.

most routines to be returned or stored in variables (outermost routines are first-class values; nested routines are second-class variables). Ada 95 allows a nested routine to be returned, but only if the scope in which it was declared is the same as, or larger than, the scope of the declared return type. This containment rule, while more conservative than strictly necessary (it forbids the Ada equivalent of Figure 3.14), makes it impossible to propagate a subroutine reference to a portion of the program in which the routine's referencing environment is not active.

# 3.6.3 Object Closures

As noted in Section 3.6.1, the referencing environment in a closure will be non-trivial only when passing a nested subroutine. This means that the implementation of first-class subroutines is trivial in a language without nested subroutines. At the same time, it means that a programmer working in such a language is missing a useful feature: the ability to pass a subroutine with context. In object-oriented languages, there is an alternative way to achieve a similar effect: we can encapsulate our subroutine as a method of a simple object, and let the object's fields hold context for the method. In Java we might write the equivalent of Example 3.32 as follows:

# EXAMPLE 3.33 An object closure in Java

```
interface IntFunc {
    public int call( int i );
}

class PlusX implements IntFunc {
    final int x;
    PlusX(int n) { x = n; }
    public int call(int i ) { return i + x; }
}

...

IntFunc f = new PlusX(2);
System.out.println(f.call(3)); // prints 5
```