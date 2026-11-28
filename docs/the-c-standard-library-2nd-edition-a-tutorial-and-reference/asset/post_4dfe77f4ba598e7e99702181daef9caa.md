
Note that you can’t specify the maximum load factor as part of the type or via a constructor argument, although this is something you might often want to set initially. To specify the maximum load factor, you have to call a member function right after construction (see Table 7.49):

```
std::unordered_set<std::string> coll; 
coll.max_load_factor(0.7);
```

The argument for `max_load_factor()` has to be a `float`. In general, a value between 0.7 and 0.8 provides a good compromise between speed and memory consumption. Note that the default maximum load factor is 1.0, which means that, usually, collisions apply before rehash happens. For this reason, if speed is an issue, you should always explicitly set the maximum load factor.

## Layout Operations

Unordered containers also provide operations to query and influence the internal layout. Table 7.49 lists these operations.

| Operation | Effect |
| :--- | :--- |
| c.hash_function() | Returns the hash function |
| c.key_eq() | Returns the equivalence predicate |
| c.bucket_count() | Returns the current number of buckets |
| c.max_bucket_count() | Returns the maximum number of buckets possible |
| c.load_factor() | Returns the current load factor |
| c.max_load_factor() | Returns the current maximum load factor |
| c.max_load_factor(val) | Sets the maximum load factor to val |
| c.rehash(bnum) | Rehashes the container so that it has a bucket size of at least bnum |
| c.reserve(num) | Rehashes the container so that it has space for at least num elements (since C++11) |

Besides `max_load_factor()`, the member functions `rehash()` and `reserve()` are important. They provide the functionality to rehash an unordered container (i.e., change the number of buckets) with a slightly different interface: Originally, with TR1, only `rehash()` was provided, which is a request to provide a hash table with a bucket size of at least the size passed. The problem was that with this interface, you still had to take the maximum load factor into account. If the maximum load factor is 0.7 and you want to be prepared for 100 elements, you have to divide 100 by 0.7 to compute the size that does not cause rehashing as long as no more than 100 elements have been inserted. That is, you have to pass 143 to `rehash()` to avoid further rehashing for up to 100 elements. With `reserve()`, this computing is done internally, so you can simply pass the number of elements the hash table should be prepared for:

```
coll.rehash(100);   //prepare for 100/max_load_factor() elements
coll.reserve(100);  //prepare for 100 elements (since C++11)
```

With `bucket_count()`, you can query the number of buckets an unordered container currently has. This value can be used for a number of member functions that provide a “bucket interface” you can use to inspect the exact internal state of an unordered container. See *Section 7.9.4, page 374*, for more details about and *Section 7.9.7, page 380*, for an example of inspecting the internal layout of an unordered container with the bucket interface.

### Providing Your Own Hash Function

All hash tables use a hash function, which maps the values of the elements that you put into the container to a specific bucket. The goal is that two equal values always yield the same bucket index, whereas for different values, different bucket entries ideally should be processed. For any range of passed values, the hash function should provide a good distribution of hash values.

The hash function has to be a function or a function object that takes a value of the element type as parameter and returns a value of type `std::size_t`. Thus, the current number of buckets is not taken into account. Mapping the return value to the range of valid bucket indexes is done internally in the container. Thus, your goal is to provide a function that maps the different element values equally distributed in the range [0,`size_t`).

Here is an example of how to provide your own hash function:

```
#include <functional>

class Customer {
... 
};

class CustomerHash
{
 public:
  std::size_t operator() (const Customer& c) const {
    return ...
  }
};

std::unordered_set<Customer, CustomerHash> custset;
```

Here, `CustomerHash` is a function object that defines the hash function for class `Customer`.

Instead of passing a function object to the type of the container, you can also pass a hash function as construction argument. Note, however, that the template type for the hash function must be set accordingly:

```
std::size_t customer_hash_func (const Customer& c)
{
  return ...
};

std::unordered_set<Customer, std::size_t (*)(const Customer&)> 
  custset(20, customer_hash_func);
```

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

```
// auxiliary generic functions to create a hash value using a seed
template <typename T>
inline void hash_val (std::size_t& seed, const T& val)
{
    hash_combine(seed,val);
}
```

```
template <typename T, typename... Types>
inline void hash_val (std::size_t& seed,
                      const T& val, const Types&... args)
{
    hash_combine(seed,val);
    hash_val(seed,args...);
}
```

```
// auxiliary generic function to create a hash value out of a heterogeneous list of arguments
```

```
template <typename... Types>
inline std::size_t hash_val (const Types&... args)
{
    std::size_t seed = 0;
    hash_val(seed, args...);
    return seed;
}
```

A convenience function implemented using variadic templates (see Section 3.1.9, page 26) allows calling hash_val() with an arbitrary number of elements of any type to process a hash value out of all these values. For example:

```
class CustomerHash
{
public:
    std::size_t operator() (const Customer& c) const {
        return hash_val(c.fname,c.lname,c.no);
    }
};
```

Internally, hash_combine() is called, which some experience has shown to be a good candidate for a generic hash function (see [HoadZobel:HashCombine]).

Especially when the input values to the hash function have specific constraints, you might want to provide your own specific hash function. In any case, to verify the effect of your own hash function, you may use the bucket interface (see Section 7.9.7, page 380).

See Section 7.9.7, page 377, for some complete examples about how to specify your own hash function. You can also use lambdas to specify the hash function (see Section 7.9.7, page 379, for details and an example).
