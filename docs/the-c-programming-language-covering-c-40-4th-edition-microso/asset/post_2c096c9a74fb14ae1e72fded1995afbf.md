
When a field, method, property, event, operator, or constructor declaration includes a static modifier, it declares a static member. In addition, a constant or type declaration implicitly declares a static member. Static members have the following characteristics:

- When a static member M is referenced in a member-access (§7.6.4) of the form E.M, E must denote a type containing M. It is a compile-time error for E to denote an instance.
- A static field identifies exactly one storage location to be shared by all instances of a given closed class type. No matter how many instances of a given closed class type are created, there is only ever one copy of a static field.
- A static function member (method, property, event, operator, or constructor) does not operate on a specific instance, and it is a compile-time error to refer to this in such a function member.

When a field, method, property, event, indexer, constructor, or destructor declaration does not include a static modifier, it declares an instance member. (An instance member is sometimes called a nonstatic member.) Instance members have the following characteristics:

- When an instance member M is referenced in a member-access (§7.6.4) of the form E.M, E must denote an instance of a type containing M. It is a binding-time error for E to denote a type.
- Every instance of a class contains a separate set of all instance fields of the class.
- An instance function member (method, property, indexer, instance constructor, or destructor) operates on a given instance of the class, and this instance can be accessed as this (§7.6.7).

The following example illustrates the rules for accessing static and instance members:

```
class Test
{
    int x;
    static int y;

    void F() {
        x = 1;       // Okay: same as this.x = 1
        y = 1;       // Okay: same as Test.y = 1
    }

    static void G() {
        x = 1;       // Error: cannot access this.x
        y = 1;       // Okay: same as Test.y = 1
    }
}
```

```
static void Main() {
    Test t = new Test();
    t.x = 1;          // Okay
    t.y = 1;          // Error: cannot access static
                      // member through instance
    Test.x = 1;       // Error: cannot access instance member
    Test.y = 1;       // through type
                      // Okay
}
```

The F method shows that in an instance function member, a simple-name (§7.6.2) can be used to access both instance members and static members. The G method shows that in a static function member, it is a compile-time error to access an instance member through a simple-name. The Main method shows that in a member-access (§7.6.4), instance members must be accessed through instances, and static members must be accessed through types.

## 10.3.8 Nested Types

A type declared within a class or struct declaration is called a *nested type*. A type that is declared within a compilation unit or namespace is called a *non-nested type*.

> **JON SKEET** I’ve heard the phrase “top-level type” used more often than “non-nested type”—and I’ve no doubt spread this nonstandard terminology myself. Considering that the vast majority of types are non-nested, it feels like the descriptive term should be something positive, rather than just an absence of nesting. That’s my excuse, anyway, and others are welcome to borrow it.

In the example

```
using System;

class A
{
    class B
    {
        static void F() {
            Console.WriteLine("A.B.F");
        }
    }
}
```

class B is a nested type because it is declared within class A, and class A is a non-nested type because it is declared within a compilation unit.

> **BRAD ABRAMS** I am not a big fan of publicly accessible nested types in a reusable library. Discoverability for nested types isn't great. Even more importantly, we already have a group mechanism—namespaces—that should be used to indicate related types.

### 10.3.8.1 Fully Qualified Names

The fully qualified name (§3.8.1) for a nested type is S.N, where S is the fully qualified name of the type in which type N is declared.

### 10.3.8.2 Declared Accessibility

Non-nested types can have public or internal declared accessibility and have internal declared accessibility by default. Nested types can have these forms of declared accessibility as well, plus one or more additional forms of declared accessibility, depending on whether the containing type is a class or struct:

- A nested type that is declared in a class can have any of five forms of declared accessibility (public, protected internal, protected, internal, or private) and, like other class members, defaults to private declared accessibility.
- A nested type that is declared in a struct can have any of three forms of declared accessibility (public, internal, or private) and, like other struct members, defaults to private declared accessibility.

The example

```
public class list
{
    // Private data structure
    private class Node
    {
        public object Data;
        public Node Next;

        public Node(object data, Node next) {
            this.Data = data;
            this.Next = next;
        }
    }

    private Node first = null;
    private Node last = null;

    // Public interface
    public void AddToFront(object o) {...}
    public void AddToBack(object o) {...}
    public object RemoveFromFront() {...}
    public object RemoveFromBack() {...}
    public int Count { get {...} }
}
```

declares a private nested class Node.

### 10.3.8.3 Hiding

A nested type may hide (§3.7.1) a base member. The new modifier is permitted on nested type declarations so that hiding can be expressed explicitly. The example

```
class Base
{
    public static void M() {
        Console.WriteLine("Base.M");
    }
}
class Derived: Base
{
    new public class M
    {
        public static void F() {
            Console.WriteLine("Derived.M.F");
        }
    }
}
class Test
{
    static void Main() {
        Derived.M.F();
    }
}
```

shows a nested class M that hides the method M defined in Base.

### 10.3.8.4 this Access

A nested type and its containing type do not have a special relationship with regard to this-access (§7.6.7). Specifically, this within a nested type cannot be used to refer to instance members of the containing type. In cases where a nested type needs access to the instance members of its containing type, access can be provided by providing the this for the instance of the containing type as a constructor argument for the nested type. The following example

```
using System;
class C
{
    int i = 123;
    public void F() {
        Nested n = new Nested(this);
        n.G();
    }
    public class Nested
    {
        C this_c;
        public Nested(C c) {
            this_c = c;
        }
        public void G() {
            Console.WriteLine(this_c.i);
        }
    }
}
class Test
{
    static void Main() {
        C c = new C();
        c.F();
    }
}
```

shows this technique. An instance of C creates an instance of Nested and passes its own this to Nested's constructor to provide subsequent access to C's instance members.

> **JON SKEET** This section of the specification may seem strange at first sight: Why bother to specify what you *can't* do? Why would anyone expect to be able to get at an instance of the containing type from an instance of a nested type? Well, in Java, that's exactly how inner classes do work. To achieve C++-like nested type behavior, you need to declare the nested type as static—which is nothing like a static class in C#!

### 10.3.8.5 Access to Private and Protected Members of the Containing Type

A nested type has access to all of the members that are accessible to its containing type, including members of the containing type that have private and protected declared accessibility. The example

```
using System;

class C
{
    private static void F() {
        Console.WriteLine("C.F");
    }

    public class Nested
    {
        public static void G() {
            F();
        }
    }
}

class Test
{
    static void Main() {
        C.Nested.G();
    }
}
```

shows a class C that contains a nested class Nested. Within Nested, the method G calls the static method F defined in C, and F has private declared accessibility.

> **JON SKEET** Again, this behavior is different from that in Java, where an outer type has access to the private members of a nested type, but not vice versa. I find the C# approach to be more sensible. It also allows for some nice patterns, such as creating an abstract class with a private constructor: All the derived classes have to be nested within the abstract class. Oddly enough, I find the main use case for this behavior is emulating Java enums.

A nested type may also access protected members defined in a base type of its containing type. In the example

```
using System;

class Base
{
    protected void F() {
        Console.WriteLine("Base.F");
    }
}
```
