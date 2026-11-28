

```
// util/pair1.cpp

#include <iostream>
#include <utility>
#include <tuple>

using namespace std;

class Foo {
public:
   Foo (tuple<int, float>) {
      cout << "Foo::Foo(tuple)" << endl;
   }
   template <typename... Args>
   Foo (Args... args) {
      cout << "Foo::Foo(args...)" << endl;
   }
};

int main()
{
   // create tuple t:
   tuple<int,float> t(1,2.22);

   // pass the tuple as a whole to the constructor of Foo:
   pair<int,Foo> p1 (42, t);

   // pass the elements of the tuple to the constructor of Foo:
   pair<int,Foo> p2 (piecewise_construct, make_tuple(42), t);
}
```

The program has the following output:

```
Foo::Foo(tuple)
Foo::Foo(args...)
```

Only where std::piecewise_construct is passed as the first argument is class Foo forced to use a constructor that takes the elements of the tuple (an int and a float) rather than a tuple as a whole. This means that in this example, the varargs constructor of Foo is called. If provided, a constructor Foo::Foo(int, float) would be called.

As you can see, both arguments would have to be a tuple to force this behavior. Therefore, the first argument, 42, is explicitly converted into a tuple, using make_tuple() (you could instead pass std::tuple(42)).

Note that this form of initialization is required to emplace() a new element into an (unordered) map or multimap (see Section 7.8.2, page 341, and Section 7.9.3, page 373).

## Convenience Function make_pair()

The make_pair() function template enables you to create a value pair without writing the types explicitly. For example, instead of

```
std::pair<int,char>(42, '0')
```

you can write the following:

```
std::make_pair(42, '0')
```

Before C++11, the function was simply declared and defined as follows:

```
namespace std {
    // create value pair only by providing the values
    template <typename T1, typename T2>
    pair<T1,T2> make_pair (const T1& x, const T2& y) {
        return pair<T1,T2>(x,y);
    }
}
```

However, since C++11, things have become more complicated because this class also deals with move semantics in a useful way. So, since C++11, the C++ standard library states that make_pair() is declared as:

```
namespace std {
    // create value pair only by providing the values
    template <typename T1, typename T2>
    pair<V1,V2> make_pair (T1&& x, T2&& y);
}
```

where the details of the returned values and their types V1 and V2 depend on the types of x and y. Without going into details, the standard now specifies that make_pair() uses move semantics if possible and copy semantics otherwise. In addition, it "decays" the arguments so that the expression make_pair("a","xy") yields a pair<const char*,const char*> instead of a pair<const char[2], const char[3]> (see Section 5.4.2, page 132).

The make_pair() function makes it convenient to pass two values of a pair directly to a function that requires a pair as its argument. Consider the following example:

```
void f(std::pair<int,const int&>);
void g(std::pair<const int,std::string>);
...
void foo() {
    f(std::make_pair(42,"empty")); // pass two values as pair
    g(std::make_pair(42,"char")); // pass two values as pair with type conversions
}
```

5 Using make_pair() should cost no runtime. The compiler should always optimize any implied overhead.

As the example shows, make_pair() works even when the types do not match exactly, because the template constructor provides implicit type conversion. When you program by using maps or multimaps, you often need this ability (see Section 7.8.2, page 341).

Note that since C++11, you can, alternatively, use initializer lists:

```
f({"42", "empty"}); // pass two values as pair
g({"42", "chair"}); // pass two values as pair with type conversions
```

However, an expression that has the explicit type description has an advantage because the resulting type of the pair is not derived from the values. For example, the expression

```
std::pair<int,float>(42,7.77)
```

does not yield the same as

```
std::make_pair(42,7.77)
```

The latter creates a pair that has double as the type for the second value (unqualified floating literals have type double). The exact type may be important when overloaded functions or templates are used. These functions or templates might, for example, provide versions for both float and double to improve efficiency.

With the new semantic of C++11, you can influence the type make_pair() yields by forcing either move or reference semantics. For move semantics, you simply use std::move() to declare that the passed argument is no longer used:

```
std::string s, t;
...
auto p = std::make_pair(std::move(s), std::move(t));
... // s and t are no longer used
```

To force reference semantics, you have to use ref(), which forces a reference type, or cref(), which forces a constant reference type (both provided by <functional>; see Section 5.4.3, page 132). For example, in the following statements, a pair refers to an int twice so that, finally, i has the value 2:

```
#include <utility>
#include <functional>
#include <iostream>

int i = 0;
auto p = std::make_pair(std::ref(i), std::ref(i)); // creates pair<int&,int&>
++p.first; // increments i
++p.second; // increments i again
std::cout << "i: " << i << std::endl; // prints i: 2
```

Since C++11, you can also use the tie() interface, defined in <tuple>, to extract values out of a pair:

```
#include <utility>
#include <tuple>
#include <iostream>

std::pair<char,char> p=std::make_pair('x','y'); // pair of two chars

char c;
std::tie(std::ignore,c) = p; // extract second value into c (ignore first one)
```

In fact, here the pair p is assigned to a tuple, where the second value is a reference to c (see Section 5.1.2, page 70, for details).

## Pair Comparisons

For the comparison of two pairs, the C++ standard library provides the usual comparison operators. Two value pairs are equal if both values are equal:

```
namespace std {
    template <typename T1, typename T2>
    bool operator== (const pair<T1,T2>& x, const pair<T1,T2>& y) {
        return x.first == y.first && x.second == y.second;
    }
}
```

In a comparison of pairs, the first value has higher priority. Thus, if the first values of two pairs differ, the result of their comparison is used as the result of the overall comparison of the pairs. If the members first are equal, the comparison of the members second yields the overall result:

```
namespace std {
    template <typename T1, typename T2>
    bool operator< (const pair<T1,T2>& x, const pair<T1,T2>& y) {
        return x.first < y.first ||
               (!(y.first < x.first) && x.second < y.second);
    }
}
```

The other comparison operators are defined accordingly.

## Examples of Pair Usage

The C++ standard library uses pairs a lot. For example, the (unordered) map and multimap containers use pair as a type to manage their elements, which are key/value pairs. See Section 7.8, page 331, for a general description of maps and multimaps, and in particular Section 6.2.2, page 179, for an example that shows the usage of type pair.

Objects of type pair are also used inside the C++ standard library in functions that return two values (see Section 7.7.2, page 323, for an example).

## 5.1.2 Tuples

Tuples were introduced in TR1 to extend the concept of pairs to an arbitrary number of elements. That is, tuples represent a heterogeneous list of elements for which the types are specified or deduced at compile time.

However, with TR1 using the language features of C++98, it was not possible to define a template for a variable number of elements. For this reason, implementations had to specify all possible numbers of elements a tuple could have. The recommendation in TR1 was to support at least ten arguments, which meant that tuples were usually defined as follows, although some implementations did provide more template parameters:

```
template <typename T0 = ..., typename T1 = ..., typename T2 = ...,
          typename T3 = ..., typename T4 = ..., typename T5 = ...,
          typename T6 = ..., typename T7 = ..., typename T8 = ...,
          typename T9 = ...>
class tuple;
```

That is, class tuple has at least ten template parameters of different types, with an implementation-specific default value used to give unused tuple elements a default type with no abilities. This was in fact an emulation of variadic templates, which in practice, however, was quite cumbersome and very limited.

With C++11, variadic templates were introduced to enable templates to accept an arbitrary number of template arguments (see Section 3.1.9, page 26). As a consequence, the declaration for class tuple, which happens in <tuple>, is now reduced to the following:

```
namespace std {
  template <typename... Types>
  class tuple;
}
```

## Tuple Operations

In principle, the tuple interface is very straightforward:

- You can create a tuple by declaring it either explicitly or implicitly with the convenience function make_tuple().
- You can access elements with the get<>() function template.

Here is a basic example of this interface:

```
// util/tuple1.cpp

#include <tuple>
#include <iostream>
#include <complex>
#include <string>
using namespace std;
```

