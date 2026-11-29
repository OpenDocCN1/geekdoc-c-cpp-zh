As a result, the statements

```
Fraction vat(19, 100); // I'm German ...
std::cout << "VAT: " << std::left << std::setw(8)
<< vat << "" << std::endl;
```

now produce the following output:

```
VAT: "19/100 "
```

Note that a user-defined overload of operator << for types of namespace std will have limitations. The reason is that it is not found in situations using ADL (argument-dependent lookup, also known as Koenig lookup). This, for example, is the case when ostream iterators are used. For example:

```
template <typename T1, typename T2>
std::ostream& operator << (std::ostream& strm, const std::pair<T1,T2>& p)
{
 return strm << "[ " << p.first << ", " << p.second << "]";
}
```

```
std::pair<int,long> p(42,77777);
std::cout << p << std::endl; // OK
```

```
std::vector<std::pair<int,long>> v;
...
```

```
std::copy(v.begin(), v.end(), // ERROR: doesn't compile:
 std::ostream_iterator<std::pair<int,long>>(std::cout,"\n"));
```

# 15.11.2 Implementing Input Operators

Input operators are implemented according to the same principle as output operators. However, input incurs the likely problem of read failures. Input functions normally need special handling of cases in which reading might fail.

When implementing a read function, you can choose between simple or flexible approaches. For example, the following function uses a simple approach, which reads a fraction without checking for error situations:

```
// io/fraction.hpp
#include <iostream>

inline
std::istream& operator >> (std::istream& strm, Fraction& f)
{
 int n, d;

 strm >> n; // read value of the numerator
```