```
list_node() : prev(this), next(this), head_node(this), val(0) {
    // empty body -- nothing else to do
}
```

Given that all of these members have simple code (pointer or integer) types, there will be no significant difference in the generated code. But suppose we have members that are themselves objects of some nontrivial class:

```
class foo : bar {
    mem1_t member1; // mem1_t and
    mem2_t member2; // mem2_t are classes
} ...
```

```
foo::foo( foo_params ) : bar( bar.args ), member1(mem1_init.val ), member2( mem2.init.val ) { ...
```

Here the use of embedded calls in the header of the foo constructor causes the compiler to call the copy constructors for the member objects, rather than calling the default (zero-argument) constructors, followed by operator= within the body of the constructor. Both semantics and performance may be different as a result.

# EXAMPLE 10.34 Constructor forwarding

When the code of one constructor closely resembles that of another, C++ also allows the member-and-base-class-initializer syntax to be used to forward one constructor to another. In Example 10.4 we introduced a new integer-parameter constructor for the list_node class of Figure 10.1. Given the existence of this new constructor, we could re-write the default (no-parameter) constructor as

```
class list_node {
    ...
    list_node() : list_node(0) { } // forward to (int) constructor
```

Any declaration of a list_node that does not provide an argument will now call the integer-parameter constructor with an argument of 0.

# EXAMPLE 10.35 Invocation of base class constructor in Java

Like C++, Java insists that a constructor for a base class be called before the constructor for a derived class. The syntax is a bit simpler, however; the initial line of the code for the derived class constructor may consist of a “call” to the base class constructor:

```
super(args);
```

(C# has a similar mechanism.) As noted in Section 10.1, super is a Java keyword that refers to the base class of the class in whose code it appears. If the call to super is missing, the Java compiler automatically inserts a call to the base class’s zero-argument constructor (in which case such a constructor must exist).