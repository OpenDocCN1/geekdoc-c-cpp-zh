
something like this:

```cpp
template<typename T> // for all types T
class Vector {
    // ...
};
```

This doesn't precisely state what is expected of an argument type T.

We call a set of requirements on a set of template arguments a *concept*. For example, a *vector* requires that its elements can be copied and moved, can have their address taken, and be default constructed (if needed). In other words, an element must meet a set of requirements, which we could call *Element*. We can make that explicit:

```cpp
template<typename T> // for all types T
requires Element<T>() // such that T is an Element
class Vector {
    // ...
};
```

This shows that a concept is really a type predicate, that is, a compile-time-evaluated (*constexpr*) function that returns true if the type argument (here, T) has the properties required by the concept (here, *Element*) and false if it does not. This notation is a bit long-winded, so a shorthand notation brings us to

```cpp
template<Element T> // for all types T, such that Element<T>() is true
class Vector {
    // ...
};
```

The mathematical vocabulary we use to describe concepts reflects the mathematical roots of concepts. Concepts represent a form of predicate logic.

The standard library provides many useful concepts, some of which we use in Chapter 19 to Chapter 21. Then, their meaning and utility will become clear.

- `range<C>()`: C can hold Elements and be accessed as a [begin:end) sequence.
- `input_iterator<In>()`: In can be used to read a sequence [b:e) once only (like an input stream).
- `output_iterator<Out>()`: Out can be used to write to output (like an output stream). We cannot read using Out.
- `forward_iterator<For>()`: For can be used to traverse a sequence [b:e) (like a linked list, a vector, or an array). We can traverse [b:e) repeatedly using For.
- `random_access_iterator<Ran>()`: Ran can be used to read and write a sequence [b:e) repeatedly and supports subscripting using [].
- `random_access_range<Ran>()`: Range with random_access_iterators.
- `equality_comparable<T>()`: We can compare two Ts for equality using == to get a Boolean result.
- `equality_comparable_with<T,U>()`: We can compare a T to a U for equality using == to get a Boolean result.
- `predicate<P,T...>()`: We can call P with a set of arguments of the N specified types T1, T2, ... to get a Boolean result.
- `indirect_unary_predicate<P>()`: We can call P with an iterator argument of type I to get a Boolean result.
- `invocable<F, T...>()`: We can call F with a set of arguments of the N specified types T1, T2, ...
- `totally_ordered<T>()`: We can compare two Ts with ==, !=, <, >, <=, and >= to get a Boolean result representing a total order.
- `totally_ordered_with<T,U>()`: We can compare a T and a U with ==, !=, <, >, <=, and >= to get a Boolean result representing a total order.
- `binary_operation<B,T,U>()`: We can use B to do an operation on two Ts.
- `binary_operation<B,T,U>()`: We can use B to do an operation on a T and a U.
- `derived_from<D,B>()`: D is publicly derived from B.
- `convertible_to<F,T>()`: An F can be converted to a T.
- `integral<T>()`: A T is an integral type (like int).
- `floating_point<T>()`: A T is a floating point type (like double).
- `copyable<T>()`: A T can be copied.
- `movable<T>()`: A T can be moved.
- `semiregular<T>()`: A T can be copied, moved, and swapped.
- `regular<T>()`: T is semiregular and equality_comparable.
- `sortable<...>()`: I is a random_access_iterator with value_type elements that can be compared using <.
- `sortable<...>()`: I is a random_access_iterator with value_type elements that can be compared using <.

There are many more to serve a variety of needs. In addition, we define a few that we need here:

- `Element<E>()`: E can be an element in a container. Roughly, that means that E is semiregular.
- Individual operations on a vector<E> can impose stricter requirements.
- `Boolean<T>()`: T can be used as a Boolean (like bool).
- `Number<N>()`: N behaves like a number, supporting +, -, *, and /.
- `Allocator<A>()`: A can be used to acquire and release memory (like the free store).

For standard-library containers and algorithms, these concepts (and many more) are specified in excruciating detail. Here, especially in Chapter 19 to Chapter 21, we use them to specify our containers and algorithms.

The type of the elements of a container or iterator type, T, is called its Value type and is often defined as a member type T::value_type; see vector and list (§19.3).

### 18.1.4 Containers and inheritance

There is one kind of combination of object-oriented programming and generic programming that people always try, but it doesn’t work: attempting to use a container of objects of a derived class as a container of objects of a base class. For example:

```cpp
vector<Shape> vs;
vector<Circle> vc;
vs = vc; // error: vector<Shape> required
void f(vector<Shape>&);
f(vc); // error: vector<Shape> required
```

But why not? After all, you say, I can convert a Circle to a Shape! Actually, no, you can't (§12.4.1). You can convert a Circle* to a Shape* and a Circle& to a Shape&, but we deliberately disabled assignment of Shapes, so that you wouldn't have to wonder what would happen if you put a Circle with a radius into a Shape variable that doesn't have a radius (§12.3.1). What would have happened – had we allowed it – would have been what is called slicing; that is, only the Shape part of the Circle would have been copied and the result would have been an incomplete Shape that would have caused run-time errors if used. It is the class object equivalent of integer truncation (§2.9). So we try again using pointers:

```cpp
vector<Shape*> vps;
vector<Circle*> vpc;
vps = vpc;    // error: vector<Shape*> required
void f(vector<Shape*>&);    // error: vector<Shape*> required
f(vpc);
```

Again, the type system resists. Why? Consider what f() might do:

```cpp
void f(vector<Shape*>& v)
{
    Shape* s = new Rectangle(Point(0,0),Point(100,100));
    v.push_back(s);    // put a Rectangle* into a vector<Shape*>
}
```

Obviously, we can put a Rectangle* into a vector<Shape*>, but not into a Circle*. After all, the Rectangle* doesn't point to a Circle. However, had the type system allowed f(vpc) that would have been exactly what it did. Inheritance is a powerful and subtle mechanism and templates do not implicitly extend its reach. There are ways of using templates to express inheritance, but they are beyond the scope of this book. Just remember that “D is a B” does not imply “C<D> is a C<B>” for an arbitrary template C – and we should value that as a protection against accidental type violations. See also PPP2,254.4.

### 18.1.5 Value template parameters

Obviously, it is useful to parameterize classes with types. How about parameterizing classes with “other things,” such as integer values and string values? Basically, any kind of argument can be useful, but a detailed description of value template parameters is beyond the scope of this book, so we will show just one example. Consider a buffer type:

```cpp
template<typename T, int sz>
class Buffer {
public:
    using value_type = T;
    const int size() { return sz; }
    // ... useful operations ...
private:
    T elem[sz];
};
```

We can use this to place fixed-sized buffers where they are needed. For example:

```cpp
Buffer<int,1024> global;
void use()
{
    Buffer<Message,12> local;
    // ...
}
```

A type like Buffer is useful when we don't want to use the free store.

### 18.2 Generalizing Vector

When we generalized Vector from a class “Vector of double” to a template “Vector of T,” we didn't review the definitions of push_back(), resize(), and reserve(). We must do that now because as they are defined in §17.8.2, §17.8.3, and §17.8.4 they make assumptions that are true for doubles, but not true for all types we'd like to use as Vector element types, such as strings and Dates:

- How do we handle a Vector<X> where X doesn't have a default value?
- How do we cope with element types that have copy operators that may throw exceptions?
- How do we ensure that elements are destroyed when we are finished with them?

Must we solve those problems? We could say, “Don’t try to make Vectors of types without default values” and “Don’t use Vectors for types with destructors in ways that cause problems.” For a facility that is aimed at “general use,” such restrictions are annoying to users and give the impression that the designer hasn't thought the problem through or doesn't really care about users. Often, such suspicions are correct, but the designers of the standard library didn't leave these warts in place. To mirror the standard-library vector, we must solve these problems.

We can handle types without a default by giving the user the option to specify the value to be used when we need a “default value”:

```cpp
template<Element T>
void Vector<T>::resize(int newsize, T def = T());
```

That is, use T() as the default value unless the user says otherwise. For example:

```cpp
Vector<double> v1;
v1.resize(100);         // add 100 copies of double{}, that is, 0.0
v1.resize(200, 0.0);    // add 100 copies of 0.0 – mentioning 0.0 is redundant
v1.resize(300, 1.0);    // add 100 copies of 1.0
```

```cpp
class No_default {
    No_default(int);      // the only constructor
};                        // ...
```

```cpp
Vector<No_default> v2(10);  // error: tries to make 10 No_default{}s
Vector<No_default> v3;      // OK: makes no elements
```
