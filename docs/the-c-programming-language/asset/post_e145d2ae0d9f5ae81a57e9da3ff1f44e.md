
For `complex<double>`, that same optimization applies. In addition, conversions from `complex<float>` and `complex<long double>` are provided (as described in §23.4.6):

```cpp
template<>
class complex<double> {
public:
    constexpr complex(double re = 0.0, double im = 0.0);
    constexpr complex(const complex<float>&);
    explicit constexpr complex(const complex<long double>&);
    // ...
};
```

Note that these specialized constructors are `constexpr`, making `complex<double>` a literal type. We could not do that for the general `complex<T>`. Also, this definition takes advantage of the knowledge that conversion from `complex<float>` to `complex<double>` is safe (it never narrows), so that we can have an implicit constructor from `complex<float>`. However, the constructor from `complex<long double>` is explicit to make narrowing less likely.

### 25.3.1.1 Implementation Specialization

Specialization can be used to provide alternative implementations of a class template for a specific set of template parameters. In that case, a specialization can even provide a representation that differs from that of the general template. For example:

```cpp
template<typename T, int N>
class Matrix;    // N-dimensional Matrix of Ts

template<typename T>
class Matrix<T, 0> {    // specialization for N==0
    T val;
    // ...
};

template<typename T>
class Matrix<T, 1> {    // specialization for N=1
    T* elem;
    int sz;    // number of elements
    // ...
};

template<typename T>
class Matrix<T, 2> {    // specialization for N=2
    T* elem;
    int dim1; // number of rows
    int dim2; // number of columns
    // ...
};
```

## 25.3.2 The Primary Template

When we have both a general definition of a template and specializations defining implementations for specific sets of template arguments, we refer to the most general template as the *primary template*. The primary template defines the interface for all specializations (§iso.14.5.5). That is, the primary template is the one used to determine if a use is valid and takes part in overload resolution. Only after a primary template has been chosen are specializations considered.

The primary template must be declared before any specialization. For example:

```cpp
template<typename T>
class List<T> {
    // ...
};

template<typename T>
class List {    // error: primary template after specialization
    // ...
};
```

The critical information supplied by the primary template is the set of template parameters that the user must supply to use it or any of its specializations. If we have defined a constraints check for a template (§24.4), the primary template is where it belongs because concepts are something a user cares about and must understand to use the template. For example:

```cpp
template<typename T>
class List {
    static_assert(Regular<T>(), "List<T>: T must be Regular");
    // ...
};
```

For technical reasons (because the language doesn't recognize constraints checks for what they are), a constraints check needs to be replicated in every specialization.

A declaration of the primary template is sufficient to allow the definition of a specialization:

```cpp
template<typename T>
class List;    // not a definition

template<typename T>
class List<T> {
    // ...
};
```

If used, the primary template must be defined somewhere (§23.7). If the primary template is never instantiated, it need not be defined. This can be used to define a template for which only a fixed set of alternative arguments are accepted. If a user specializes a template, that specialization must be in scope for every use of the template with the type for which it was specialized. For example:

```cpp
template<typename T>
class List {
    // ...
};

List<int> li;

template<typename T>
class List<T> {          // error: specialization used before defined
    // ...
};
```

Here, List was specialized for int after List<int> had been used.

It is essential that every use of a template for a given set of template arguments be implemented by the same specialization. If not, the type system is broken, so that identical uses of a template in different places may yield different results and objects created in different parts of a program may not be compatible. Clearly that would be disastrous, so a programmer must take care that explicit specialization is consistent throughout a program. In principle, implementations are capable of detecting inconsistent specialization, but the standard does not require them to and some don't.

All specializations of a template must be declared in the same namespace as the primary template. If used, a specialization that is explicitly declared (as opposed to generated from a more general template) must also be explicitly defined somewhere (§23.7). In other words, explicitly specializing a template implies that no (other) definition is generated for that specialization.

## 25.3.3 Order of Specialization

One specialization is more specialized than another if every argument list that matches its specialization pattern also matches the other, but not vice versa. For example:

```cpp
template<typename T>
class Vector;                    // general; the primary template
template<typename T>
class Vector<T*>;                // specialized for any pointer
template<>
class Vector<void*>;             // specialized for void*
```

Every type can be used as a template argument for the most general Vector, but only pointers can be used for Vector<T*> and only void* can be used for Vector<void*>.

The most specialized version will be preferred over the others in declarations of objects, pointers, etc. (§25.3).

A specialization pattern can be specified in terms of types composed using the constructs allowed for template parameter deduction (§23.5.2).

## 25.3.4 Function Template Specialization

Specialization is also useful for template functions (§25.2.5.1). However, we can overload functions, so we see less specialization. Furthermore, C++ supports only complete specialization for functions (§iso.14.7), so we use overloading where we might have tried partial specialization.

Consider the Shell sort from §12.5 and §23.5. Those versions compare elements using < and swap elements using detailed code. A better definition would be:

```cpp
template<typename T>
bool less(T a, T b)
{
    return a < b;
}

template<typename T>
void sort(Vector<T>& v)
{
    const size_t n = v.size();

    for (int gap = n/2; 0 < gap; gap /= 2)
        for (int i = gap; i < n; ++i)
            for (int j = i-gap; 0 <= j; j -= gap)
                if (less(v[j+gap], v[j]))
                    swap(v[j], v[j+gap]);
}
```

This does not improve the algorithm itself, but it allows improvements to its implementation. We now have less and swap as named entities for which we can provide improved versions. Such names are often referred to as customization points.

As written, sort() will not sort a Vector<char*> correctly because < will compare the two char*s. That is, it will compare the addresses of the first char in each string. Instead, we would like to compare the characters pointed to. A simple specialization of less() for const char* will take care of that:

```cpp
template<>
bool less<const char*>(const char* a, const char* b)
{
    return strcmp(a, b) < 0;
}
```

As for classes (§25.3), the template<> prefix says that this is a specialization that can be specified without a template parameter. The <const char*> after the template function name means that this specialization is to be used in cases where the template argument is const char*. Because the template argument can be deduced from the function argument list, we need not specify it explicitly. So, we can simplify the definition of the specialization:

```cpp
template<>
bool less<>(const char* a, const char* b)
{
    return strcmp(a, b) < 0;
}
```

Given the template<> prefix, the second empty <> is redundant, so we would typically simply write:
