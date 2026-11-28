# 5.1 Pairs and Tuples

In C++98, the first version of the C++ standard library, a simple class was provided to handle value pairs of different types without having to define a specific class. The C++98 class was used when a value pair was returned by standard functions and the container elements were key/value pairs.

TR1 introduced a tuple class, which extended this concept for an arbitrary but still limited number of elements. Implementations did portably allow tuples with up to ten elements of different types.

With C++11, the tuple class was reimplemented by using the concept of variadic templates (see Section 3.19, page 26). Now, there is a standard tuple class for a heterogeneous collection of any size. In addition, class pair is still provided for two elements and can be used in combination with a two-element tuple.

However, the pair class of C++11 was also extended a lot, which to some extent demonstrates the enhancements that C++ as a language and its library received with C++11.

# 5.1.1 Pairs

The class pair treats two values as a single unit. This class is used in several places within the C++ standard library. In particular, the container classes map, multimap, unordered_map, and unordered_multimap use pairs to manage their elements, which are key/value pairs (see Section 7.8, page 331). Other examples of the use of pairs are functions that return two values, such as minmax() (see Section 5.5.1, page 134).

The structure pair is defined in <utility> and provides the operations listed in Table 5.1. In principle, you can create, copy/assign/swap, and compare a pair<. In addition, there are type definitions for first_type and second_type, representing the types of the first and second values.

# Element Access

To process the values of the pair direct access to the corresponding members is provided. In fact, the type is declared as struct instead of class so that all members are public:

```
namespace std {
    template <typename T1, typename T2>
    struct pair {
        // member
        T1 first;
        T2 second;
        ...
    };
}
```