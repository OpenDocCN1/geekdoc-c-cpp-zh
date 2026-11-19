
![](img/12fdd2321a174fc4308428425c32fe0d_383_0.png)

FIGURE 10.11 Text File Browser

- 3. QTextEdit provides methods for undo and redo. Investigate these features and discuss the operations that can be undone or redone.

## 10.8 Review Questions

- 1. What are the main features of a QMainWindow?
- 2. How can you install a QMenuBar in a QMainWindow?
- 3. How can you save and later restore the size, position, and arrangements of widgets for a GUI app?
- 4. What is a central widget?
- 5. How does a widget become the central widget?
- 6. What are dock widgets for?
- 7. How many dock widgets can you have in one application?
- 8. How can you use dock widgets?
- 9. What is an action?
- 10. How can you use actions?
- 11. What is an action group? Why would you have one in your application?
- 12. How can you make your application available to people who can't understand English?

## Generics and Containers

This chapter covers more deeply the subject of generics. Generics are classes and functions that can operate just as easily on objects as on primitive types. Qt container classes are generic, template-based classes, and we show the use of lists, sets, and maps. This chapter also discusses overloaded operators, managed containers, and implicit sharing.

### 11.1 Generics and Templates

C++ supports four distinct categories of types:

- Primitives: `int`, `char`, `float`, `double`, etc.
- Pointers
- Instances of `class/struct`
- Arrays

Because there is no common base type for these four distinct type categories, writing generic functions and classes that can operate on multiple type categories would be difficult without the use of **templates**. Templates provide a means for the C++ compiler to generate different versions of classes and functions with parameterized types

and common behavior. They are distinguished by the use of the keyword `template` and a template parameter enclosed in angle brackets `<>`.

A **template parameter** differs from a function parameter in that it can be used to pass not only values and types, but also type expressions.

```cpp
template <class T> class String { ... };
template <class T, int max> class Buffer {
    T v[max];
};
String<char> sl;
Buffer<int, 10> intBuf10;
```

#### 11.1.1 Function Templates

Function templates create type-checked functions that work on the same pattern. Example 11.1 defines a template function that raises a value of type `T` to the power `exp` by repeatedly applying the `operator*=` .

#### EXAMPLE 11.1 src/templates/template-demo.cpp

```cpp
[ ... ]
template <class T> T power (T a, int exp) {
    T ans = a;
    while (--exp > 0) {
        ans *= a;
    }
    return (ans);
}
```

Once again, the compiler must do extra work to provide this convenient feature of C++. The compiler scans your code and generates as many different function bodies as necessary, based on the argument types supplied in the function calls, so that all calls can be resolved at compile-time, as shown in Example 11.2. Even though the word `class` is in the template parameter, `T` can be a class _or_ a primitive type. In this example, the only limitation on the type `T` is that it must be a type for which the `operator*=` is defined.

#### EXAMPLE 11.2 src/templates/template-demo.cpp

```cpp
[ . . . ]

int main() {
    Complex z(3,4), z1;
    Fraction f(5,6), f1;
    int n(19);
    z1 = power(z,3);                            1
    f1 = power(f,4);                            2
    z1 = power<Complex>(n, 4);                  3
    z1 = power(n,5);                            4
}
```

- 1. First instantiation: T is Complex.
- 2. Second instantiation: T is Fraction.
- 3. Supply an explicit template parameter if the actual argument is not “specific” enough.
   This results in a call to a function that was already instantiated.
- 4. Which version gets called?

Each time the compiler sees a template function used for the first time with a specific combination of parameter types, we say the template is **instantiated**. Subsequent uses of `power(Complex, int)` or `power(Fraction, int)` translate into ordinary function calls.

> NOTE One important difference between overloaded functions and multiple specializations of the same template function is that overloaded functions must return the same type. Example 11.2 shows different versions of the template `power()` function with different return types. Overloaded functions must have the same return type.

##### 11.1.1.1 Exercises: Function Templates

- 1. Complete Example 11.2. In particular, write a generic `Complex` and `Fraction` class, and fix `main()` so that it works and uses those classes.

- 2. Write a template version of `swap()`, based on Example 5.13. Write client code to test it thoroughly.

- 3. Are there any types for which `swap()` does not work?

- 4. Specify the restrictions on the class parameter in your template swap function.

#### 11.1.2 Class Templates

Like functions, classes can use parameterized types. A class template specifies how to produce generic data structures of a particular type. All Qt container classes and, of course, all containers in the Standard Template Library (STL), are parameterized. The parameter is the answer to the question, “Container of what?” Figure 11.1 shows a UML diagram of two template classes.

![](img/12fdd2321a174fc4308428425c32fe0d_388_0.png)

FIGURE 11.1 Template-Based Stack

UML locates the template parameter in a small offset box in the upper-right corner of the class box. Example 11.3 contains definitions for these classes.

#### EXAMPLE 11.3 src/containers/stack/stack.h

```cpp
[ . . . ]

#include <QDebug>
template<class T> class Node {
public:
    Node( T value ): m_Value(value), m_Next(0) {}
    ~Node() ;
    T GetValue() const { return m_Value;}
    void setValue( T value) {m_Value = value;}
    Node<T>* getNext() const {return m_Next;}
    void setNext(Node<T>* next) {m_Next = next;}

private:
    T m_Value;
    Node<T>* m_Next;
};

template<class T> Node<T>::~Node() {
    qDebug() << m_Value << " deleted " << endl;
    if(m_Next) {
        delete m_Next;
    }
}

template<class T> class Stack {
public:
    Stack(): m_Head(0), m_Count(0) {}
    ~Stack<T>() { delete m_Head; }
    void push(const T& t);
    T pop();
    T top() const;
    int count() const;
private:
    Node<T>* m_Head;
    int m_Count;
};
```

All template definitions (classes *and* functions) must appear in the header file. This is necessary for the compiler to generate code from a template declaration.

Notice in both Example 11.3 and Example 11.4 the required template declaration code: `template<class T>` precedes each class or function definition that has a template parameter in its name.

#### EXAMPLE 11.4 src/containers/stack/stack.h

```cpp
[ . . . ]

template <class T> void Stack<T>::push(const T& value) {
    Node<T>* newNode = new Node<T>(value);
    newNode->setNext(m_Head);
    m_Head = newNode;
    ++m_Count;
}

template <class T> T Stack<T>::pop() {
    Node<T>* popped = m_Head;
    if (m_Head == 0) {
        m_Head = m_Head->getNext();
        T retval = popped->getValue();
        popped->setNext(0);
        delete popped;
        --m_Count;
    }
    return retval;
}

return 0;
}
```

The creation of objects is handled generically in the template function, push(). The destructor for the Node<T> class recursively deletes Node pointers until it reaches one with a zero m_next pointer. Controlling creation and destruction of Node<T> objects this way enables Stack<T> to completely manage its dynamic memory. Example 11.5 contains some client code to demonstrate these classes.

#### EXAMPLE 11.5 src/containers/stack/main.cpp

```cpp
#include <QDebug>
#include <string>
#include "stack.h"

int main() {
    Stack<int> intStack1, intStack2;
}
```

This is a consequence of the fact that calling delete on a pointer automatically invokes the destructor associated with that pointer.
