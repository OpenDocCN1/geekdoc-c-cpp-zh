
## 5.6 Math

C++ wasn't designed primarily with numerical computation in mind. However, C++ is heavily used for numerical computation and the standard library reflects that.

### 5.6.1 Mathematical Functions and Algorithms

In `<cmath>`, we find the "usual mathematical functions," such as sqrt(), log(), and sin() for arguments of type float, double, and long double (§40.3). Complex number versions of these functions are found in `<complex>` (§40.4).

In `<numeric>`, we find a small set of generalized numerical algorithms, such as accumulate(). For example:

```cpp
void f()
{
    list<double> lst {1, 2, 3, 4, 5, 9999.99999};
    auto s = accumulate(lst.begin(),lst.end(),0.0); // calculate the sum
    cout << s << '\n'; // print 10014.9999
}
```

These algorithms work for every standard-library sequence and can have operations supplied as arguments (§40.6).

### 5.6.2 Complex Numbers

The standard library supports a family of complex number types along the lines of the *complex* class described in §2.3. To support complex numbers where the scalars are single-precision floating-point numbers (`floats`), double-precision floating-point numbers (`doubles`), etc., the standard library `complex` is a template:

```cpp
template<typename Scalar>
class complex {
public:
    complex(const Scalar& re={}, const Scalar& im={});
    // ...
};
```

The usual arithmetic operations and the most common mathematical functions are supported for complex numbers. For example:

```cpp
void f(complex<float> fl, complex<double> db)
{
    complex<long double> ld {fl+sqrt(db)};
    db += fl*3;
    fl = pow(1/fl,2);
    // ...
}
```

The sqrt() and pow() (exponentiation) functions are among the usual mathematical functions defined in `<complex>`. For more details, see §40.4.

### 5.6.3 Random Numbers

Random numbers are useful in many contexts, such as testing, games, simulation, and security.

The diversity of application areas is reflected in the wide selection of random number generators provided by the standard library in `<random>`. A random number generator consists of two parts:

- [1] an engine that produces a sequence of random or pseudo-random values.
- [2] a distribution that maps those values into a mathematical distribution in a range.

Examples of distributions are uniform_int_distribution (where all integers produced are equally likely), normal_distribution ("the bell curve"), and exponential_distribution (exponential growth); each for some specified range. For example:

```cpp
using my_engine = default_random_engine;
// type of engine
using my_distribution = uniform_int_distribution<>;
// type of distribution
my_engine re {};
// the default engine
my_distribution one_to_six {1,6};
// distribution that maps to the ints 1..6
auto die = bind(one_to_six,re);
// make a generator
int x = die();
// roll the die: x becomes a value in [1:6]
```

The standard-library function bind() makes a function object that will invoke its first argument (here, one_to_six) given its second argument (here, re) as its argument (§33.5.1). Thus a call die() is equivalent to a call one_to_six(re).

Thanks to its uncompromising attention to generality and performance one expert has deemed the standard-library random number component "what every random number library wants to be when it grows up." However, it can hardly be deemed "novice friendly." The using statements makes what is being done a bit more obvious. Instead, I could just have written: `auto die = bind(uniform_int_distribution<>{1,6}, default_random_engine{});` Which version is the more readable depends entirely on the context and the reader.

For novices (of any background) the fully general interface to the random number library can be a serious obstacle. A simple uniform random number generator is often sufficient to get started.

For example:

```cpp
Rand_int rnd {1,10};
// make a random number generator for [1:10]
int x = rnd();
// x is a number in [1:10]
```

So, how could we get that? We have to get something like die() inside a class Rand_int:

```cpp
class Rand_int {
public:
    Rand_int(int low, int high) :dist{low,high} { }
    int operator()() { return dist(re); }
    // draw an int
private:
    default_random_engine re;
    uniform_int_distribution<> dist;
};
```

That definition is still "expert level," but the use of Rand_int() is manageable in the first week of a C++ course for novices. For example:

```cpp
int main()
{
    Rand_int rnd {0,4};
    // make a uniform random number generator
    vector<int> histogram(5);
    // make a vector of size 5
    for (int i=0; i!=200; ++i)
        ++histogram[rnd()]; // fill histogram with the frequencies of numbers [0:4]
    for (int i = 0; i!=histogram.size(); ++i) {
        // write out a bar graph
        cout << i << '\t';
        for (int j=0; j!=histogram[i]; ++j)
            cout << ' *';
        cout << endl;
    }
}
```

The output is a (reassuringly boring) uniform distribution (with reasonable statistical variation):

```
0
 ***********************************
1
 *******************************
2
 *******************************
3
 *******************************
4
 *******************************
```

There is no standard graphics library for C++, so I use "ASCII graphics." Obviously, there are lots of open source and commercial graphics and GUI libraries for C++, but in this book I'll restrict myself to ISO standard facilities.

For more information about random numbers, see §40.7.

### 5.6.4 Vector Arithmetic

The vector described in §4.4.1 was designed to be a general mechanism for holding values, to be flexible, and to fit into the architecture of containers, iterators, and algorithms. However, it does not support mathematical vector operations. Adding such operations to vector would be easy, but its generality and flexibility precludes optimizations that are often considered essential for serious numerical work. Consequently, the standard library provides (in `<valarray>`) a vector-like template, called valarray, that is less general and more amenable to optimization for numerical computation:

```cpp
template<typename T>
class valarray {
// ...
};
```

The usual arithmetic operations and the most common mathematical functions are supported for valarrays. For example:

```cpp
void f(valarray<double>& a1, valarray<double>& a2)
{
    valarray<double> a = a1*3.14+a2/a1; // numeric array operators *, +, /, and =
    a2 += a1*3.14;
    a = abs(a);
    double d = a2[7];
    // ...
}
```

For more details, see §40.5. In particular, valarray offers stride access to help implement multidimensional computations.

### 5.6.5 Numeric Limits

In `<limits>`, the standard library provides classes that describe the properties of built-in types – such as the maximum exponent of a float or the number of bytes in an int; see §40.2. For example, we can assert that a char is signed:

```cpp
static_assert(numeric_limits<char>::is_signed,"unsigned characters!");
static_assert(100000<numeric_limits<int>::max()),"small ints!");
```

Note that the second assert (only) works because `numeric_limits<int>::max()` is a constexpr function (§2.2.3, §10.4).

### 5.7 Advice

- [1] Use resource handles to manage resources (RAII); §5.2.
- [2] Use unique_ptr to refer to objects of polymorphic type; §5.2.1.
- [3] Use shared_ptr to refer to shared objects; §5.2.1.
- [4] Use type-safe mechanisms for concurrency; §5.3.
- [5] Minimize the use of shared data; §5.3.4.
- [6] Don't choose shared data for communication because of "efficiency" without thought and preferably not without measurement; §5.3.4.
- [7]
