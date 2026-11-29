**Dev 569.1** Values whose integer type has a rank that is less than or equal to that of the type `intptr_t` may be converted to a pointer type.

**Dev 569.1** Integer values may be converted to a pointer type provided all such conversions are commented in the source code and accompanied by a rationale document.

# ### Example

```
```c
char *p_c = (char *)43;
```
```

Except as previously specified, the result is implementation-defined, might not be correctly aligned, might not point to an entity of the referenced type, and might be a trap representation.⁵⁶

# ### Commentary

This is a complete list of all the issues that need to be considered when relying on such a conversion. The integer constant zero is a special case. C does not provide any mechanisms for checking that a pointer is well-formed in the sense of being correctly aligned or pointing at an object whose lifetime has not terminated.

There is a long-standing developer assumption that a pointer type occupies the same number of value bits as the type **long**. The growing availability of processors using 64-bit addressing support for type **long long** (which often means a 32-bit representation is used for type **long**) means that uncertainty over the minimum rank of the integer type needed to represent a pointer value is likely to grow. The introduction of the typedef name `intptr_t` is intended to solve this problem.

# ### C++

> > *A pointer converted to an integer of sufficient size (if any such exists on the implementation) and back to the same pointer type will have its original value; mappings between pointers and integers are otherwise implementation-defined.*

The C++ Standard provides a guarantee— a round path conversion via an integer type of sufficient size (provided one exists) delivers the original value. Source developed using a C++ translator may contain constructs whose behavior is implementation-defined in C.

The C++ Standard does not discuss trap representations for anything other than floating-point types.

# ### Other Languages

The above issues are not specific to C, but generic to languages designed to run on a wide range of processors. Anything that could go wrong in one language could go equally wrong in another.

# ### Common Implementations

Most implementations take the pattern of bits in the integer value and interpret them as a pointer value. They do not perform any additional processing on the bit pattern (address representations used by implementations are discussed elsewhere).

Just because the equality sizeof(char *) == sizeof(int *) holds does not mean that the same representations are used. For instance, one Data General MV/ECLIPSE C compiler used different representations, although the sizes of the pointer types were the same. The IAR PICmicro compiler[622] provides access to more than 10 different kinds of banked storage. Pointers to this storage can be 1, 2, or 3 bytes in size. On such a host, the developer needs to be aware of the storage bank referred to by a particular pointer. Converting an integer type to a pointer type using the ILE C compiler for the IBM AS/400[627] causes the right four bytes of the 16-byte pointer to hold the integer value. This pointer value cannot be dereferenced.