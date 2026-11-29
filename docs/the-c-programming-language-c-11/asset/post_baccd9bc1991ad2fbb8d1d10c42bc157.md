
a special meaning in a few contexts but can be used as an identifier elsewhere. For example:

```cpp
int override = 7;

struct Dx : Base {
    int override;
    int f() override
    {
        return override + ::override;
    }
};
```

Don't indulge in such cleverness; it complicates maintenance. The only reason that override is a contextual keyword, rather than an ordinary keyword, is that there exists a significant amount of code that has used override as an ordinary identifier for decades. The other contextual keyword is final (§20.3.4.2).

## 20.3.4.2 final

When we declare a member function, we have a choice between virtual and not virtual (the default). We use virtual for functions we want writers of derived classes to be able to define or redefine. We base our choice on the meaning (semantics) of our class:

- Can we imagine the need for further derived classes?
- Does a designer of a derived class need to redefine the function to achieve a plausible aim?
- Is overriding a function error-prone (i.e., is it hard for an overriding function to provide the expected semantics of a virtual function)?

If the answer is "no" to all three questions, we can leave the function non-virtual to gain simplicity of design and occasionally some performance (mostly from inlining). The standard library is full of examples of this.

Far more rarely, we have a class hierarchy that starts out with virtual functions, but after the definition of a set of derived classes, one of the answers becomes "no". For example, we can imagine an abstract syntax tree for a language where all language constructs have been defined as concrete node classes derived from a few interfaces. We only need to derive a new class if we change the language. In that case, we might want to prevent our users from overriding virtual functions because the only thing such overrides could do would be to change the semantics of our language. That is, we might want to close our design to modification from its users. For example:

```cpp
struct Node { // interface class
    virtual Type type() = 0;
    // ...
};
```

```cpp
class If_statement : public Node {
public:
    Type type() override final; // prevent further overriding
    // ...
};
```

In a realistic class hierarchy, there would be several intermediate classes between the general interface (here: Node) and the derived class representing a specific language construct (here, if_statement). However, the key point about this example is that Node::type() is meant to be overridden (that's why it's declared virtual) and its override if_statement::type() is not (that's why it's declared final). After using final for a member function, it can no longer be overridden and an attempt to do so is an error. For example:

```cpp
class Modified_if_statement : public If_statement {
public:
    Type type() override; // error: if_statement::type() is final
    // ...
};
```

We can make every virtual member function of a class final; just add final after the class name. For example:

```cpp
class For_statement final : public Node {
public:
    Type type() override;
    // ...
};
```

```cpp
class Modified_for_statement : public For_statement { // error: For_statement is final
    Type type() override;
    // ...
};
```

For good and bad, adding final to the class not only prevents overriding, it also prevents further derivation from a class. There are people who use final to try to gain performance – after all, a non-virtual function is faster than a virtual one (by maybe 25% on a modern implementation) and offers greater opportunities for inlining (§12.1.5). However, do not blindly use final as an optimization aid; it affects the class hierarchy design (often negatively), and the performance improvements are rarely significant. Do some serious measurements before claiming efficiency improvements. Use final where it clearly reflects a class hierarchy design that you consider proper. That is, use final to reflect a semantic need.

A final specifier is not part of the type of a function and cannot be repeated in an out-of-class definition. For example:

```cpp
class Derived : public Base {
void f() final; // OK if Base has a virtual f()
void g() final; // OK if Base has a virtual g()
// ...
};
```

```cpp
void Derived::f() final // error: final out of class
{ ... }

void g() final     // OK
{
    ...
}
```

Like `override` (§20.3.4.1), `final` is a contextual keyword. That is, `final` has a special meaning in a few contexts but can be used as an ordinary identifier elsewhere. For example:

```cpp
int final = 7;

struct Dx : Base {
    int final;

    int f() final
    {
        return final + ::final;
    }
};
```

Don't indulge in such cleverness; it complicates maintenance. The only reason that `final` is a contextual keyword, rather than an ordinary keyword, is that there exist a significant amount of code that has used `final` as an ordinary identifier for decades. The other contextual keyword is `override` (§20.3.4.1).

## 20.3.5 using Base Members

Functions do not overload across scopes (§12.3.3). For example:

```cpp
struct Base {
    void f(int);
};

struct Derived : Base {
    void f(double);
};
```

```cpp
void use(Derived d)
{
    d.f();     // call Derived::f(double)
    Base& br = d;
    Base::f(); // call Base::f(int)
}
```

This can surprise people, and sometimes we want overloading to ensure that the best matching member function is used. As for namespaces, `using`-declarations can be used to add a function to a scope. For example:

```cpp
struct D2 : Base {
    using Base::f;     // bring all fs from Base into D2
    void f(double);
};
```

```cpp
void use2(D2 d)
{
    d.f(1); // call D2::f(int), that is, Base::f(int)
    Base& br = d;
    br.f(1); // call Base::f(int)
}
```

This is a simple consequence of a class also being considered a namespace (§16.2).

Several using-declarations can bring in names from multiple base classes. For example:

```cpp
struct B1 {
    void f(int);
};

struct B2 {
    void f(double);
};

struct D : B1, B2 {
    using B1::f;
    using B2::f;
    void f(char);
};
```

```cpp
void use(D d)
{
    d.f(1); // call D::f(int), that is, B1::f(int)
    d.f('a'); // call D::f(char)
    d.f(1.0); // call D::f(double), that is, B2::f(double)
}
```

We can bring constructors into a derived class scope; see §20.3.5.1. A name brought into a derived class scope by a using-declaration has its access determined by the placement of the using-declaration; see §20.5.3. We cannot use using-directives to bring all members of a base class into a derived class.

## 20.3.5.1 Inheriting Constructors

Say I want a vector that's just like std::vector, but with guaranteed range checking. I can try this:

```cpp
template<class T>
struct Vector : std::vector<T> {
    T& operator[](size_type i) { check(i); return this->operator[](i); }
    const T& operator[](size_type i) const { check(i); return this->operator[](i); }
    void check(size_type i) { if (this->size()<i) throw range_error("Vector::check() failed"); }
};
```

Unfortunately, we would soon find out that this definition is rather incomplete. For example:

```cpp
Vector<int> v { 1, 2, 3, 5, 8 }; // error: no initializer-list constructor
```

A quick check will show that Vector failed to inherit any constructors from std::vector.

That's not an unreasonable rule: if a class adds data members to a base or requires a stricter class invariant, it would be a disaster to inherit constructors. However, Vector did not do anything like that.

We solve the problem by simply saying that the constructors should be inherited:

```cpp
template<class T>
struct Vector : std::vector<T> {
    using std::vector<T>::vector; // inherit constructors
    T& operator[](size_type i) { check(i); return this->operator[](i); }
    const T& operator[](size_type i) const { check(i); return this->operator[](i); }
    void check(size_type i) { if (this->size()<i) throw Bad_index(i); }
};
```

```cpp
Vector<int> v { 1, 2, 3, 5, 8 }; // OK: use initializer-list constructor from std::vector
```

This use of using is exactly equivalent to its use for ordinary functions (§14.4.5, §20.3.5).

If you so choose, you can shoot yourself in the foot by inheriting constructors in a derived class in which you define new member variables needing explicit initialization:

```cpp
struct B1 {
    B1(int) { }
};
```

```cpp
struct D1 : B1 {
    using B1::B1; // implicitly declares D1(int)
    string s; // string has a default constructor
    int x; // we "forgot" to provide for initialization of x
};
```

```cpp
void test()
{
    D1 d(6); // oops: d.x is not initialized
    D1 e; // error: D1 has no default constructor
}
```

The reason that D1::s is initialized and D1::x is not is that the inheriting constructor is equivalent to a constructor that simply initializes the base. In this case, we might equivalently have written:

```cpp
struct D1 : B1 {
    D1(int i) : B1(i) { }
    string s; // string has a default constructor
    int x; // we "forgot" to provide for initialization of x
};
```

One way to remove the bullet from your foot is by adding an in-class member initializer (§17.4.4):
