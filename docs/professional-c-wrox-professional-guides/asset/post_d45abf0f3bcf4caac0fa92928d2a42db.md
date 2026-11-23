
```
map<int, int> m;
for (unsigned int i = 0; i < ITERATIONS; ++i) {
    int rnd = gen();
    // Search map for a key = rnd. If found, add 1 to the value associated
    // with that key. If not found, add the key to the map with value 1.
    ++(m[rnd]);
}
// Write to a CSV file
ofstream of("res.csv");
for (unsigned int i = DIST_START; i <= DIST_END; ++i) {
    of << i << ", ";
    auto res = m.find(i);
    of << (res != m.end() ? res->second : 0) << endl;
}
```

Code snippet from Random\uniform_int_distribution.cpp

The resulting data can then be used to generate a graphical representation. The graph of the preceding uniform Mersenne twister is shown in Figure 16-1.

![](img/54b594caaf7430c479dc1b5dd490a4e6_620_0.png)

FIGURE 16-1

The horizontal axis represents the range in which random numbers are generated. The graph clearly shows that all numbers between 1 and 99 are randomly chosen around 10,000 times and that the distribution of the generated random numbers is uniform across the entire range.

The example can be modified to generate random numbers according to a normal distribution instead of a uniform distribution. Only two small changes are required. First, the creation of the distribution is modified as follows:

```
normal_distribution<double> dist(50, 10);
```

Because normal distributions use doubles instead of integers, you also need to modify the call to gen():

```
int rnd = static_cast<int>(gen());
```

Figure 16-2 shows a graphical representation of the random numbers generated according to the normal distribution.

![](img/54b594caaf7430c479dc1b5dd490a4e6_621_0.png)

FIGURE 16-2

The graph clearly shows that most of the generated random numbers will be around the center of the range. In this example, the value 50 will be randomly chosen around 40,000 times, while values like 20 or 80 will be chosen randomly only around 500 times.

## TUPLES

The std::pair class, introduced in Chapter 12, can store two values, each with a specific type. The type of each value should be known at compile time. The following is a short example:

```
pair<int, string> p1(16, "Hello World");
pair<bool, float> p2(true, 0.1234);
cout << "p1 = (" << p1.first << ", " << p1.second << ")" << endl;
cout << "p2 = (" << p2.first << ", " << p2.second << ")" << endl;
```

The output is as follows:

```
p1 = (16, Hello World)
p2 = (1, 0.123)
```

C++11 introduces the std::tuple class, defined in the <tuple> header file. A tuple is a generalization of a pair, and allows you to store any number of values, each with its own specific type. Just like a pair, a tuple has a fixed size and fixed value types, determined at compile time.

A tuple can be created with a tuple constructor, specifying the template types and specifying the actual values. For example, the following code creates a tuple where the first element is an integer, the second element a string, and the last element a Boolean:

```
typedef tuple<int, string, bool> MyTuple;
MyTuple t1(16, "Test", true);
```

Code snippet from Tuple\Tuple.cpp

std::get<i>() is used to get the i-th element from a tuple, where i is a 0-based index; that is <0> is the first element of the tuple, <1> is the second element of the tuple and so on. The value returned will have the correct type for that index in the tuple:

```
cout << "t1 = (" << get<0>(t1) << ", " << get<1>(t1)
<< ", " << get<2>(t1) << ")" << endl;
// Outputs: t1 = (16, Test, 1)
```

Code snippet from Tuple\Tuple.cpp

You can check that get<i>() returns the correct type by using typeid(), from the <typeinfo> header. The output of the following code should say that the value returned by get<1>(t1) is indeed a std::string:

```
cout << "Type of get<1>(t1) = " << typeid(get<1>(t1)).name() << endl;
// Outputs: Type of get<1>(t1) = class std::basic_string<char,
// struct std::char_traits<char>, class std::allocator<char> >
```

Code snippet from Tuple\Tuple.cpp

> The exact string returned by typeid() is compiler dependent. The preceding output is from Visual C++ 2010.

The size of a tuple can be queried with the std::tuple_size template. Note that tuple_size requires you to specify the type of the tuple (MyTuple in this case) and not an actual tuple instance like t1:

```
cout << "Tuple Size = " << tuple_size<MyTuple>::value << endl;
// Outputs: Tuple Size = 3
```

Code snippet from Tuple\Tuple.cpp

Another way to create a tuple is to use the std::make_tuple() utility function. This function only needs the actual values and will deduce the types automatically at compile time. Because of the automatic deduction of types, you cannot use & to specify a reference. If you want to use make_tuple() to generate a tuple containing a reference or a constant reference, then you need to use ref() or cref(), respectively, as is demonstrated in the following example. The ref() and cref() helpers are defined in the <functional> header file. For example, the following make_tuple() call will result in a tuple of type tuple<int, double, string, const string>:

```
double d = 3.14;
string str1 = "Test";
auto t2 = make_tuple(16, ref(d), ref(str1), cref(str1));
```

Code snippet from Tuple\Tuple.cpp

To test the double reference in the t2 tuple, the following three lines of code first write the value of the double variable to the console. It then uses get<1>(t2), which will actually return a reference because ref() was used for the second tuple element. The second line changes the value of the variable referenced and the last line shows that the value of d is indeed changed through the reference stored in the tuple:

```
cout << "d * 2 = " << d << endl;
get<1>(t2) *= 2;
cout << "d * 2 = " << d << endl;
// Outputs: d = 3.14
//
// Outputs: d = 6.28
```

Code snippet from Tuple\Tuple.cpp

The following block of code demonstrates something similar, but uses strings. It tries to change the value of the variable referenced by the third element of the tuple, which works perfectly because of the use of ref(), which results in a strings. However, trying to change the variable referenced by the fourth element will fail because that is a const string:

```
cout << "str = " << str1 << endl;
get<2>(t2) = "Hello";
// get<3>(t2) = "Hello"; // ERROR: would be an error because of cref
cout << "str = " << str1 << endl;
// Outputs: str = Test
```

Code snippet from Tuple\Tuple.cpp

Tuples can also contain other containers. The following line creates a tuple where the first element is a string and the second element is a vector of integers:

```
tuple<string, vector<int>> t1("Test", {1, 2, 3, 4});
```

The standard defines a std::tie() utility function, which generates a tuple of references. The following example first creates a tuple consisting of an integer, a string, and a Boolean value. It then creates three variables: an integer, a string, and a Boolean and writes the values of those variables to the console. The `tie(i, str, b)` call will create a `tuple` containing a reference to `i`, a reference to `str`, and a reference to `b`. The assignment operator is used to assign `tuple t1` to the result of `tie()`. Since the result of `tie()` is a `tuple` of references, the assignment actually changes the values in the three separate variables as is shown by the output of the values after the assignment:

```
tuple<int, string, bool> t1(16, "Test", true);
int i = 0;
string str;
bool b = false;
cout << "Before: i = " << i << ", str = \"" << str << "\", b = " << b << endl;
tie(i, str, b) = t1;
cout << "After: i = " << i << ", str = \"" << str << "\", b = " << b << endl;
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_624_0.png)

Code snippet from Tuple/tuple_tie.cpp

The result is as follows:

```
Before: i = 0, str = "", b = 0
After: i = 16, str = "Test", b = 1
```

You can use `std::tuple_cat()` to concatenate two tuples into one tuple. In the following example, the type of `t3` will be `tuple<int, string, bool, double, string>`:

```
tuple<int, string, bool> t1(16, "Test", true);
tuple<double, string> t2(3.14, "string 2");
auto t3 = tuple_cat(t1, t2);
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_624_1.png)

Code snippet from Tuple/tuple_cat.cpp

Tuples also support the following comparison operators: `==`, `!=`, `<`, `>`, `<=` and `>=`. For the comparison operators to work, the element types defined in the `tuple` should support them as well. For example:

```
tuple<int, string> t1(123, "def");
tuple<int, string> t2(123, "abc");
if (t1 < t2)
    cout << "t1 < t2" << endl;
else
    cout << "t1 >= t2" << endl;
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_624_2.png)

Code snippet from Tuple/tuple_comparison.cpp

The output should be as follows:

```
t1 >= t2
```

Iterating over the values of a tuple is unfortunately not straightforward. You cannot write a simple loop and call something like `get<i>(mytuple)` because the value of `i` must be known at compile
