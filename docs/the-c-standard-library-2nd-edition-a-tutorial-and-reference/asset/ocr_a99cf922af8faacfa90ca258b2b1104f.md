Here, customer_hash_func() is passed as second constructor argument with its type “pointer to a function taking a Customer and returning a std::size_t” passed as second template argument.

If a special hash function is not passed, the default hash function hash<> is used, which is provided as a function object in <functional> for “common” types: all integral types, all floating-point types, pointers, strings, and some special types.15 For all other types, you have to provide your own hash function.

Providing a good hash function is trickier than it sounds. As a rule of thumb, you might use the default hash functions to specify your own hash functions. A naive approach would be to simply add all hash values for those attributes that are relevant for the hash function. For example:

```
class CustomerHash
{
public:
    std::size_t operator() (const Customer& c) const {
        return std::hash<std::string>()(c.fname) +
        std::hash<std::string>()(c.lname) +
        std::hash<long>()(c.no);
    }
};
```

Here, the hash value returned is just the sum of the hash value for the Customer’s attributes fname, lname, and no. If the predefined hash functions for the types of these attributes work fine for the given values, the result is the sum of three values in the range [0,std::size_t). According to the common overflow rules, the resulting value should then also be reasonably well distributed.

Note, however, that experts will claim that this is still a poor hash function and that providing a good hash function can be very tricky. In addition, providing such a hash function doesn’t seem as easy as it should be.

A better approach is the following, which uses a hash function provided by Boost (see Boost) and a more convenient interface:

```
// cont/hashval.hpp
#include <functional>
//from boost (functional/hash):
// see http://www.boost.org/doc/libs/1_35_0/doc/html/hash/combine.html
template <typename T>
inline void hash_combine (std::size_t& seed, const T& val)
{
    seed ^= std::hash<T>()(val) + 0x9e3779b9 + (seed<<6) + (seed>>2);
}
```