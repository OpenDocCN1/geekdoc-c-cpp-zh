
call operator and the application operator. So ( ) in pred("first") is given a meaning by larger_than::operator(), just as subscripting in v[i] is given a meaning by vector::operator[].

## 21.4.1 An abstract view of function objects

We have here a mechanism that allows for a “function” to “carry around” data that it needs. Clearly, function objects provide us with a very general, powerful, and convenient mechanism. Consider a more general notion of a function object:

```cpp
class F {
  S s; // abstract example of a function object
public:
  F(const S& ss) : s(ss) { /* establish initial state */ }
  T operator()(const S& ss) const
  {
    // do something with ss to s
    // return a value of type T (T is often void, bool, or S)
  }

  const S& state() const { return s; } // reveal state
  void reset(const S& ss) { s = ss; } // reset state
};
```

An object of class F holds data in its member s. If needed, a function object can have many data members. Another way of saying that something holds data is that it “has state.” When we create an F, we can initialize that state. Whenever we want to, we can read that state. For F, we provided an operation, state(), to read that state and another, reset(), to write it. However, when we design a function object we are free to provide any way of accessing its state that we consider appropriate. And, of course, we can directly or indirectly call the function object using the normal function call notation. We defined F to take a single argument when it is called, but we can define function objects with as many parameters as we need.

Use of function objects is the main method of parameterization in the STL. We use function objects to specify what we are looking for in searches (§21.3), for defining sorting criteria (§21.4.2), for specifying arithmetic operations in numerical algorithms (§21.5), for defining what it means for values to be equal (§21.8), and for much more. The use of function objects is a major source of flexibility and generality.

Function objects are usually very efficient. In particular, passing a small function object by value to a template function typically leads to optimal performance. The reason is simple, but surprising to people more familiar with passing functions as arguments: typically, passing a function object leads to significantly smaller and faster code than passing a function! This is true only if the object is small (something like zero, one, or two words of data) or passed by reference and if the function call operator is small (e.g., a simple comparison using <) and defined to be inline (e.g., has its definition within its class itself). Most of the examples in this chapter – and in this book – follow this pattern. The basic reason for the high performance of small and simple function objects is that they preserve sufficient type information for compilers to generate optimal code. Even older compilers with unsophisticated optimizers can generate a simple “greater-than” machine instruction for the comparison in Larger_than rather than calling a function. Calling a function typically takes 10 to 50 times longer than executing a simple comparison operation. In addition, the code for a function call is several times larger than the code for a simple comparison.

## 21.4.2 Predicates on class members

As we have seen, standard algorithms work well with sequences of elements of basic types, such as int and double. However, in some application areas, containers of class values are far more common. Consider an example that is key to applications in many areas, sorting a record by several criteria:

```cpp
struct Record {
    string name;       // standard string for ease of use
    char addr[24];     // old style to match database layout
    // ...
};
```

```cpp
vector<Record> vr;
```

Sometimes we want to sort vr by name, and sometimes we want to sort it by address. Unless we can do both elegantly and efficiently, our techniques are of limited practical interest. Fortunately, doing so is easy. We can write

```cpp
// ...
sort(vr.begin(), vr.end(), Cmp_by_name());    // sort by name
// ...
sort(vr.begin(), vr.end(), Cmp_by_addr());    // sort by addr
// ...
```

Cmp_by_name is a function object that compares two Records by comparing their name members. Cmp_by_addr is a function object that compares two Records by comparing their addr members. To allow the user to specify such comparison criteria, the standard library sort algorithm takes an optional third argument specifying the sorting criteria. Cmp_by_name() creates a Cmp_by_name for sort() to use to compare Records. That looks OK — meaning that we wouldn't maintain code that looked like that. Now all we have to do is to define Cmp_by_name and Cmp_by_addr:

```cpp
// different comparisons for Record objects:

struct Cmp_by_name {
    bool operator()(const Record& a, const Record& b) const
    { return a.name < b.name; }
};

struct Cmp_by_addr {
    bool operator()(const Record& a, const Record& b) const
    { return strncmp(a.addr, b.addr, 24) < 0; } // !!!
};
```

The Cmp_by_name class is pretty obvious. The function call operator, operator()(), simply compares the name strings using the standard string's < operator. However, the comparison in Cmp_by_addr is ugly. That is because we chose an ugly representation of the address: an array of 24 characters (not zero terminated). We chose that partly to show how a function object can be used to hide ugly and error-prone code and partly because this particular representation was once presented to me as a challenge: “an ugly and important real-world problem that the STL can’t handle.” Well, the STL could. The comparison function uses the standard C (and C++) library function strncmp() that compares fixed-length character arrays returning a negative number if the second “string” comes lexicographically after the first. Look it up should you ever need to do such an obscure comparison (e.g., §B.10.3).

## 21.5 Numerical algorithms

Most of the standard library algorithms deal with data management issues: they copy, sort, search, etc. data. However, a few help with numerical computations. These numerical algorithms can be important when you compute, and they serve as examples of how you can express numerical algorithms within the STL framework.

There are just four STL-style standard library numerical algorithms:

| Function | Description |
| :--- | :--- |
| `x=accumulate(b,e,i)` | Add a sequence of values; e.g., for (a,b,c,d) produce a+b+c+d. The type of the result x is the type of the initial value i. |
| `x=inner_product(b,e,b2,i)` | Multiply pairs of values from two sequences and sum the results; e.g., for (a,b,c,d) and (e,f,g,h) produce a*e+b*f+c*g+d*h. The type of the result x is the type of the initial value i. |
| `r=partial_sum(b,e,r)` | Produce the sequence of sums of the first n elements of a sequence; e.g., for (a,b,c,d) produce (a, a+b, a+b+c, a+b+c+d). |
| `r=adjacent_difference(b,e,b2,r)` | Produce the sequence of differences between elements of a sequence; e.g., for (a,b,c,d) produce (a,b-a,c-b,d-c). |

They are found in <numerics>. We'll describe the first two here and leave it for you to explore the other two if you feel the need.

### 21.5.1 Accumulate

The simplest and most useful numerical algorithm is accumulate(). In its simplest form, it adds a sequence of values:

```cpp
template<class In, class T> T accumulate(In first, In last, T init)
{
    while (first!=last) {
        init = init + *first;
        ++first;
    }
    return init;
}
```

Given an initial value, init, it simply adds every value in the [first:last) sequence to it and returns the sum. The variable in which the sum is computed, init, is often referred to as the accumulator. For example:

```cpp
int a[] = { 1, 2, 3, 4, 5 };
cout << accumulate(a, a+sizeof(a)/sizeof(int), 0);
```

This will print 15, that is, 0+1+2+3+4+5 (0 is the initial value). Obviously, accumulate() can be used for all kinds of sequences:
