
## Cost of Run-Time Polymorphism

- typically, run-time polymorphism does not come without run-time cost in terms of both time and memory
- in some contexts, cost can be significant
- typically, virtual functions implemented using virtual function table
- each polymorphic class has virtual function table containing pointers to all virtual functions for class
- each polymorphic class object has pointer to virtual function table
- memory cost to store virtual function table and pointer to table in each polymorphic object
- in most cases, impossible for compiler to inline virtual function calls since function to be called cannot be known until run time
- each virtual function call is made through pointer, which adds overhead

- when derived type known at compile time, may want behavior similar to virtual functions but without run-time cost (by performing binding at compile time instead of run time)
- can be achieved with technique known as curiously-recurring template pattern (CRTP)
- class Derived derives from class template instantiation using Derived itself as template argument
- example:

```cpp
template <class Derived>
class Base {
    // ...
};

class Derived : public Base<Derived> {
    // ...
};
```

```cpp
#include <iostream>

template <class Derived>
class Base {
public:
    void interface() {
        std::cout << "Base::interface called\n";
        static_cast<Derived*>(this)->implementation();
    }
    // ...
};

class Derived : public Base<Derived> {
public:
    void implementation() {
        std::cout << "Derived::implementation called\n";
    }
    // ...
};

int main() {
    Derived d;
    d.interface();
    // calls Base::interface which, in turn, calls
    // Derived::implementation
    // no virtual function call, however

}
```

```cpp
class TreeNode {
public:
    enum Kind {RED, BLACK}; // kinds of nodes
    TreeNode *left(); // get left child node
    TreeNode *right(); // get right child node
    Kind kind(); // get kind of node
    // ...
};

template <class Derived>
class GenericVisitor {
public:
    void visit_preorder(TreeNode* node) {
        if (node) {
            process_node(node);
            visit_preorder(node->left());
            visit_preorder(node->right());
        }
    }

    void visit_inorder(TreeNode* node) { /* ... */ }
    void visit_postorder(TreeNode* node) { /* ... */ }
    void process_red_node(TreeNode* node) { /* ... */ };
    void process_black_node(TreeNode* node) { /* ... */ };
private:
    Derived& derived() { return *static_cast<Derived*>(this); }

    void process_node(TreeNode* node) {
        if (node->kind() == TreeNode::RED) {
            derived().process_red_node(node);
        } else {
            derived().process_black_node(node);
        }
    }
};

class SpecialVisitor : public GenericVisitor<SpecialVisitor> {
public:
    void process_red_node(TreeNode* node) { /* ... */ }
};

int main() {
    SpecialVisitor v;
}
```

```cpp
#include <cassert>

template<class Derived>
struct Comparisons {
    friend bool operator==(const Comparisons<Derived>& x,
                    const Comparisons<Derived>& y) {
        const Derived& xr = static_cast<const Derived&>(x);
        const Derived& yr = static_cast<const Derived&>(y);
        return !(xr < yr) && !(yr < xr);
    }
    // operator!= and others
};

class Widget : public Comparisons<Widget> {
public:
    Widget(bool b, int i) : b_(b), i_(i) {}
    friend bool operator<(const Widget& x, const Widget& y)
    {return x.i_ < y.i_;}
private:
    bool b_;
    int i_;
};

int main() {
    Widget w1(true, 1);
    Widget w2(false, 1);
    assert(w1 == w2);
}
```

```cpp
#include <iostream>
#include <cstdint>

template <class T>
class Counter {
public:
    Counter() {++count_;}
    Counter(const Counter&) {++count_;}
    ~Counter() {--count_;}
    static std::size_t howMany() {return count_;}
private:
    static std::size_t count_;
};

template <class T>
std::size_t Counter<T>::count_ = 0;

// inherit from Counter to count objects
class Widget: private Counter<Widget> {
public:
    using Counter<Widget>::howMany;
    // ...
};

int main() {
    Widget w1; int c1 = Widget::howMany();
    Widget w2, w3; int c2 = Widget::howMany();
    std::cout << c1 << ' ' << c2 << '\n';
}
```

## Section 2.7.3

### Multiple Inheritance and Virtual Inheritance

### Multiple Inheritance

- language allows derived class to inherit from more than one base class
- multiple inheritance (MI): deriving from more than one base class
- although multiple inheritance not best solution for most problems, does have some compelling use cases
- one compelling use case is for inheriting interfaces by deriving from abstract base classes with no data members
- when misused, multiple inheritance can lead to very convoluted code
- in multiple inheritance contexts, ambiguities in naming can arise
- for example, if class `Derived` inherits from classes `Base1` and `Base2`, each of which have member called `x`, name `x` can be ambiguous in some contexts
- scope resolution operator can be used to resolve ambiguous names

### Ambiguity Resolution Example

```cpp
class Base1 {
public:
    void func();
    // ...
};

class Base2 {
    void func();
    // ...
};

class Derived : public Base1, public Base2 {
public:
    // ...
};

int main() {
    Derived d;
    d.func(); // ERROR: ambiguous function call
    d.Base1::func(); // OK: invokes Base1::func
    d.Base2::func(); // OK: invokes Base2::func
}
```

```cpp
class Input_stream {
public:
    virtual ~Input_stream() {}
    virtual int read_char() = 0;
    virtual int read(char* buffer, int size) = 0;
    virtual bool is_input_ready() const = 0;
    // ...(all pure virtual, no data)
};

class Output_stream {
public:
    virtual ~Output_stream() {}
    virtual int write_char(char c) = 0;
    virtual int write(char* buffer, int size) = 0;
    virtual int flush_output() = 0;
    // ... (all pure virtual, no data)
};

class Input_output_stream : public Input_stream,
    public Output_stream {
    // ...
};
```

- use of multiple inheritance can lead to so called dreaded diamond scenario
- dreaded diamond inheritance pattern has following form:

![](img/c86dde5803a22b036ed54d757bc4f205_432_0.png)

- class D will have *two* subobjects of class A, since class D (indirectly) inherits twice from class A
- situation like one above probably undesirable and often sign of poor design

```cpp
class Base {
public:
    // ...
protected:
    int data_;
};

class D1 : public Base { /* ... */ };

class D2 : public Base { /* ... */ };

class Join : public D1, public D2 {
public:
    void method() {
        data_ = 1; // ERROR: ambiguous
        D1::data_ = 1; // OK: unambiguous
    }
};

int main() {
    Join* j = new Join();
    Base* b;
    b = j; // ERROR: ambiguous
    b = static_cast<D1*>(j); // OK: unambiguous
}
```

- when using multiple inheritance, may want to ensure that only one instance of base-class object can appear in derived-class object
- virtual base class: base class that is only ever included once in derived class, even if derived from multiple times
- virtual inheritance: when derived class inherits from base class that is virtual
- virtual inheritance can be used to avoid situations like dreaded diamond pattern
- order of construction: virtual base classes constructed first in depth-first left-to-right traversal of graph of base classes, where left-to-right refers to order of appearance of base class names

```cpp
class Base {
public:
    // ...
protected:
    int data_;
};

class D1 : public virtual Base { /* ... */ };

class D2 : public virtual Base { /* ... */ };

class Join : public D1, public D2 {
public:
    void method() {
        data_ = 1; // OK: unambiguous
    }
};

int main() {
    Join* j = new Join();
    Base* b = j; // OK: unambiguous
}
```
