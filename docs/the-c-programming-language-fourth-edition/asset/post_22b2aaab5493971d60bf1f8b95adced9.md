
data, like public data, cannot easily be restructured because there is no good way of finding every use. Thus, protected data becomes a software maintenance problem.

Fortunately, you don't have to use protected data; private is the default in classes and is usually the better choice. In my experience, there have always been alternatives to placing significant amounts of information in a common base class for derived classes to use directly.

However, none of these objections are significant for protected member functions; protected is a fine way of specifying operations for use in derived classes. The Ival_slider in §21.2.2 is an example of this. Had the implementation class been private in this example, further derivation would have been infeasible. On the other hand, making bases providing implementation details public invites mistakes and misuse.

## 20.5.2 Access to Base Classes

Like a member, a base class can be declared private, protected, or public. For example: class X : public B { /* ... */ };

```cpp
class Y : protected B { /* ... */ };
```

```cpp
class Z : private B { /* ... */ };
```

The different access specifiers serve different design needs:

- **public** derivation makes the derived class a subtype of its base. For example, X is a kind of B. This is the most common form of derivation.
- **private** bases are most useful when defining a class by restricting the interface to a base so that stronger guarantees can be provided. For example, **B** is an implementation detail of **Z**. The **Vector** of pointers template that adds type checking to its **Vector<void*>** base from §25.3 is a good example.
- **protected** bases are useful in class hierarchies in which further derivation is the norm. Like **private** derivation, **protected** derivation is used to represent implementation details. The **Ival_slider** from §21.2.2 is a good example.

The access specifier for a base class can be left out. In that case, the base defaults to a private base for a **class** and a public base for a **struct**. For example:

```cpp
class XX : B { /* ... */ };
// B is a private base
```

```cpp
struct YY : B { /* ... */ };
// B is a public base
```

People expect base classes to be **public** (that is, to express a subtype relationship), so the absence of an access specifier for a base is likely to be surprising for a **class** but not for a **struct**.

The access specifier for a base class controls the access to members of the base class and the conversion of pointers and references from the derived class type to the base class type. Consider a class **D** derived from a base class **B**:

- If B is a **private** base, its public and protected members can be used only by member functions and friends of **D**. Only friends and members of **D** can convert a **D*** to a **B***.
- If B is a **protected** base, its public and protected members can be used only by member functions and friends of **D** and by member functions and friends of classes derived from **D**. Only friends and members of **D** and friends and members of classes derived from **D** can convert a **D*** to a **B***.
- If B is a **public** base, its public members can be used by any function. In addition, its protected members can be used by members and friends of **D** and members and friends of classes derived from **D**. Any function can convert a **D*** to a **B***.

This basically restates the rules for member access (§20.5). When designing a class, we choose access for bases in the same way as we do for members. For an example, see **Ival_slider** in §21.2.2.

### 20.5.2.1 Multiple Inheritance and Access Control

If the name of a base class can be reached through multiple paths in a multiple-inheritance lattice (§21.3), it is accessible if it is accessible through any path. For example:

```cpp
struct B {
    int m;
    static int sm;
    // ...
};
```

```cpp
class D1 : public virtual B { /* ... */ };
class D2 : public virtual B { /* ... */ };
class D12 : public D1, private D2 { /* ... */ };
D12* pd = new D12;
B* pb = pd;
// OK: accessible through D1
int i1 = pd->m;
// OK: accessible through D1
```

If a single entity is reachable through several paths, we can still refer to it without ambiguity. For example:

```cpp
class X1 : public B { /* ... */ };
class X2 : public B { /* ... */ };
class XX : public X1, public X2 { /* ... */ };
XX* pxx = new XX;
int i1 = pxx->m;
// error, ambiguous: XX::X1::B::m or XX::X2::B::m?
int i2 = pxx->sm;
// OK: there is only one B::sm in an XX (sm is a static member)
```

## 20.5.3 using-Declarations and Access Control

A using-declaration (§14.2.2, §20.3.5) cannot be used to gain access to additional information. It is simply a mechanism for making accessible information more convenient to use. On the other hand, once access is available, it can be granted to other users. For example:

```cpp
class B {
private:
    int a;
protected:
    int b;
public:
    int c;
};
class D : public B {
public:
    using B::a;
    // error : B::a is private
    using B::b;
    // make B::b publicly available through D
};
```

When a using-declaration is combined with private or protected derivation, it can be used to specify interfaces to some, but not all, of the facilities usually offered by a class. For example:

```cpp
class BB : private B {
    // give access to B::b and B::c, but not B::a
public:
    using B::b;
    using B::c;
};
```

See also §20.3.5.

## 20.6 Pointers to Members

A pointer to member is an offset-like construct that allows a programmer to indirectly refer to a member of a class. The operators ->* and .* are arguably the most specialized and least used C++ operators. Using ->, we can access a member of a class, m, by naming it: p->m. Using ->*, we can access a member that (conceptually) has its name stored in a pointer to member, ptom: p->*ptom.

This allows us to access members with their names passed as arguments. In both cases, p must be a pointer to an object of an appropriate class.

A pointer to member cannot be assigned to a void* or any other ordinary pointer. A null pointer (e.g., nullptr) can be assigned to a pointer to member and then represents “no member.”

### 20.6.1 Pointers to Function Members

Many classes provide simple, very general interfaces intended to be invoked in several different ways. For example, many “object-oriented” user interfaces define a set of requests to which every object represented on the screen should be prepared to respond. In addition, such requests can be presented directly or indirectly from programs. Consider a simple variant of this idea:

```cpp
class Std_interface {
public:
    virtual void start() = 0;
    virtual void suspend() = 0;
    virtual void resume() = 0;
    virtual void quit() = 0;
    virtual void full_size() = 0;
    virtual void small() = 0;
    virtual ~Std_interface() {}
};
```

The exact meaning of each operation is defined by the object on which it is invoked. Often, there is a layer of software between the person or program issuing the request and the object receiving it.

Ideally, such intermediate layers of software should not have to know anything about the individual operations such as resume() and full_size(). If they did, the intermediate layers would have to be updated each time an operation changed. Consequently, such intermediate layers simply transmit data representing the operation to be invoked from the source of the request to its recipient.

One simple way of doing that is to send a `string` representing the operation to be invoked. For example, to invoke `suspend()` we could send the string `"suspend"`. However, someone has to create that string and someone has to decode it to determine to which operation it corresponds – if any.

Often, that seems indirect and tedious. Instead, we might simply send an integer representing the operation. For example, `2` might be used to mean `suspend()`. However, while an integer may be convenient for machines to deal with, it can get pretty obscure for people. We still have to write code to determine that `2` means `suspend()` and to invoke `suspend()`.

However, we can use a pointer to member to indirectly refer to a member of a class. Consider `Std_interface`. If I want to invoke `suspend()` for some object without mentioning `suspend()` directly, I need a pointer to member referring to `Std_interface::suspend()`. I also need a pointer or reference to the object I want to suspend. Consider a trivial example:

```cpp
using Pstd_mem = void (Std_interface::*)(); // pointer-to-member type
void f(Std_interface* p)
{
    Pstd_mem s = &Std_interface::suspend;
    // pointer to suspend()
    p->suspend(); // direct call
    p->*s(); // call through pointer to member
}
```

A `pointer to member` can be obtained by applying the address-of operator, `&`, to a fully qualified class member name, for example, `&Std_interface::suspend`. A variable of type “pointer to member of class X” is declared using a declarator of the form `X::*`.
