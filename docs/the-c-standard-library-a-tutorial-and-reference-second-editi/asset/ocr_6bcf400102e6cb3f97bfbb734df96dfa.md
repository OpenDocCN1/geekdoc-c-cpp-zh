Whenever values are considered to be equal according to the current equivalence criterion, they should also yield the same hash values according to the current hash function. For this reason, an unordered container that is instantiated with a nondefault equivalence predicate usually needs a nondeterministic hash function as well.

# 7.9.3 Other Operations for Unordered Containers

The remaining operations for unordered containers are more or less the same as for associative containers.

# Nonmodifying Operations

Unordered containers provide the nonmodifying operations listed in Table 7.50.

| Operation | Effect |
|---|---|
| `c.empty()` | Returns whether the container is empty (equivalent to `size()==0` but might be faster) |
| `c.size()` | Returns the current number of elements |
| `c.max_size()` | Returns the maximum number of elements possible |
| `c1 == c2` | Returns whether `c1` is equal to `c2` |
| `c1 != c2` | Returns whether `c1` is not equal to `c2` (equivalent to `!(c1==c2)`) |

# Table 7.50. Nonmodifying Operations of Unordered Containers

Note again that for comparisons, only operators == and != are provided for unordered containers.16 In worst-case scenarios, they might, however, provide quadratic complexity.

# Special Search Operations

Unordered containers are optimized for fast searching of elements. To benefit from this behavior, the containers provide special search functions (see Table 7.51). These functions are special versions of general algorithms that have the same name. You should always prefer the optimized versions for unordered containers to achieve constant complexity instead of the linear complexity of the general algorithms, provided that the hash values are evenly distributed. For example, a search in a collection of 1,000 elements requires on average only 1 comparison instead of 10 for associative containers and 500 for sequence containers (see Section 2.2, page 10). See Section 7.7.2, page 319, for a detailed description of these member functions, including an example program that demonstrates their application.