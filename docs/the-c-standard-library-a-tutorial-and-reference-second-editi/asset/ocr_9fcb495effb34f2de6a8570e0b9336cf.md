```
#include <utility>
#include <tuple>
#include <iostream>

std::pair<char,char> p=std::make_pair('x','y'); // pair of two chars

char c;
std::tie(std::ignore,c) = p; // extract second value into c (ignore first one)
```

In fact, here the pair p is assigned to a tuple, where the second value is a reference to c (see Section 5.1.2, page 70, for details).

# Pair Comparisons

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

# Examples of Pair Usage

The C++ standard library uses pairs a lot. For example, the (unordered) map and multimap containers use pairs as a type to manage their elements, which are key/value pairs. See Section 7.8, page 331, for a general description of maps and multimaps, and in particular Section 6.2.2, page 179, for an example that shows the usage of type pair.

Objects of type pair are also used inside the C++ standard library in functions that return two values (see Section 7.7.2, page 323, for an example).