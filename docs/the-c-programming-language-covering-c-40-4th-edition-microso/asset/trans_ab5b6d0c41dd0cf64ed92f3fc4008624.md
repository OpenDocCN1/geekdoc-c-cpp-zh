

在该类的静态字段首次使用之前，于实现相关的时间执行。示例

```
using System;
class Test
{
    static void Main() {
        Console.WriteLine("{0} {1}", B.Y, A.X);
    }
    public static int F(string s) {
        Console.WriteLine(s);
        return 1;
    }
}
class A
{
    public static int X = Test.F("Init A");
}
class B
{
    public static int Y = Test.F("Init B");
}
```

might produce either this output:

Init A
Init B
1 1

or this output:

Init B
Init A
1 1

The variation is possible because the execution of X's initializer and Y's initializer could occur in either order; they are constrained only to occur before the references to those fields. However, in the example

```
using System;
class Test
{
    static void Main() {
        Console.WriteLine("{0} {1}", B.Y, A.X);
    }
    public static int F(string s) {
        Console.WriteLine(s);
        return 1;
    }
}
class A
{
    static A() {}
    public static int X = Test.F("Init A");
}
class B
{
    static B() {}
    public static int Y = Test.F("Init B");
}
```

the output must be

Init B
Init A
1 1

because the rules for when static constructors execute (as defined in §10.12) provide that B's static constructor (and hence B's static field initializers) must run before A's static constructor and field initializers.

### 10.5.5.2 实例字段初始化

The instance field variable initializers of a class correspond to a sequence of assignments that are executed immediately upon entry to any one of the instance constructors (§10.11.1) of that class. The variable initializers are executed in the textual order in which they appear in the class declaration. The class instance creation and initialization process is described further in §10.11.

A variable initializer for an instance field cannot reference the instance being created. Thus it is a compile-time error to reference this in a variable initializer, because it is a compile-time error for a variable initializer to reference any instance member through a simple-name.

In the example

```
class A
{
    int x = 1;
    int y = x + 1; // Error: reference to instance member of this
}
```

the variable initializer for y results in a compile-time error because it references a member of the instance being created.

## 10.6 方法

A *method* is a member that implements a computation or action that can be performed by an object or class. Methods are declared using *method-declarations*:

```
method-declaration:
    method-header method-body

method-header:
    attributes_opt method-modifiers_opt partial return-type member-name
    type-parameter-list_opt ( formal-parameter-list_opt )
    type-parameter-constraints-clauses_opt

method-modifier:
    method-modifier
    method-modifiers method-modifier

method-modifier:
    new
    public
    protected
    internal
    private
    static
    virtual
    sealed
    override
    abstract
    extern

return-type:
    type
    void

member-name:
    identifier
    interface-type . identifier

method-body:
    block
    ;
```

A method-declaration may include a set of attributes (§17) and a valid combination of the four access modifiers (§10.3.5) and the new (§10.3.4), static (§10.6.2), virtual (§10.6.3), override (§10.6.4), sealed (§10.6.5), abstract (§10.6.6), and extern (§10.6.7) modifiers.

A declaration has a valid combination of modifiers if all of the following are true:

- The declaration includes a valid combination of access modifiers (§10.3.5).
- The declaration does not include the same modifier multiple times.
- The declaration includes at most one of the following modifiers: static, virtual, and override.
- The declaration includes at most one of the following modifiers: new and override.
- If the declaration includes the abstract modifier, then the declaration does not include any of the following modifiers: static, virtual, sealed, or extern.
- If the declaration includes the private modifier, then the declaration does not include any of the following modifiers: virtual, override, or abstract.
- If the declaration includes the sealed modifier, then the declaration also includes the override modifier.
- If the declaration includes the partial modifier, then it does not include any of the following modifiers: new, public, protected, internal, private, virtual, sealed, override, abstract, or extern.

The return-type of a method declaration specifies the type of the value computed and returned by the method. The return-type is void if the method does not return a value. If the declaration includes the partial modifier, then the return type must be void.

The member-name specifies the name of the method. Unless the method is an explicit interface member implementation (§13.4.1), the member-name is simply an identifier. For an explicit interface member implementation, the member-name consists of an interface-type followed by a "." and an identifier.

The optional type-parameter-list specifies the type parameters of the method (§10.1.3). If a type-parameter-list is specified, the method is a generic method. If the method has an extern modifier, a type-parameter-list cannot be specified.

The optional formal-parameter-list specifies the parameters of the method (§10.6.1).

The optional type-parameter-constraints-clauses specify constraints on individual type parameters (§10.1.5) and may be specified only if a type-parameter-list is also supplied, and if the method does not have an override modifier.

The return-type and each of the types referenced in the formal-parameter-list of a method must be at least as accessible as the method itself (§3.5.4).

For abstract and extern methods, the method-body consists simply of a semicolon. For partial methods, the method-body may consist of either a semicolon or a block. For all other methods, the method-body consists of a block, which specifies the statements to execute when the method is invoked.

The name, the type parameter list, and the formal parameter list of a method define the signature (§3.6) of the method. Specifically, the signature of a method consists of its name, the number of type parameters, and the number, modifiers, and types of its formal parameters. For these purposes, any type parameter of the method that occurs in the type of a formal parameter is identified not by its name, but rather by its ordinal position in the type argument list of the method. The return type is not part of a method's signature, nor are the names of the type parameters or the formal parameters.

The name of a method must differ from the names of all other nonmethods declared in the same class. In addition, the signature of a method must differ from the signatures of all other methods declared in the same class, and two methods declared in the same class may not have signatures that differ solely by ref and out.

The method's type-parameters are in scope throughout the method-declaration, and can be used to form types throughout that scope in return-type, method-body, and type-parameter-constraints-clauses but not in attributes.

All formal parameters and type parameters must have different names.

### 10.6.1 方法参数

The parameters of a method, if any, are declared by the method's formal-parameter-list.

```
formal-parameter-list:
    fixed-parameters
    fixed-parameters , parameter-array
    parameter-array

fixed-parameters:
    fixed-parameter
    fixed-parameters , fixed-parameter

fixed-parameter:
    attributes_opt parameter-modifier_opt type identifier default-argument_opt

default-argument:
    = expression
```

```
parameter-modifier:
    ref
    out
    this
```

```
parameter-array:
    attributes_opt params array-type identifier
```

The formal parameter list consists of one or more comma-separated parameters, of which only the last may be a parameter-array.

A fixed-parameter consists of an optional set of attributes (§17); an optional ref, out, or this modifier; a type; an identifier; and an optional default-argument. Each fixed-parameter declares a parameter of the given type with the given name. The this modifier designates the method as an extension method and is allowed only on the first parameter of a static method. Extension methods are further described in §10.6.9.

A fixed-parameter with a default-argument is known as an *optional parameter*, whereas a fixed-parameter without a default-argument is a *required parameter*. A required parameter may not appear after an optional parameter in a formal-parameter-list.

> **CHRISTIAN NAGEL** Attention must be paid to optional parameters in regard to versioning. The compiler takes default arguments and adds them to the caller in the assembly of the caller. If the default argument changes to a new value with a new version of the code, the caller still contains the old value if the code is not recompiled.

A ref or out parameter cannot have a default-argument. The expression in a default-argument must be one of the following:

- A constant-expression.
- An expression of the form new S(), where S is a value type.
- An expression of the form default(S), where S is a value type.

The expression must be implicitly convertible by an identity or nullable conversion to the type of the parameter.

If optional parameters occur in an implementing partial method declaration (§10.2.7), in an explicit interface member implementation (§13.4.1), or in a single-parameter indexer declaration (§10.9), the compiler should give a warning, since these members can never be invoked in a way that permits arguments to be omitted.

