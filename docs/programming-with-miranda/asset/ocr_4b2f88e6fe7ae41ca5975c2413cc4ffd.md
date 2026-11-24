The functions declared within the **abstype** body provide the public interface to the new type; that is, values of this type can only be manipulated via the public interface functions.

Note that the **abstype** itself merely specifies the _name_ of a new type and the _types_ of the interface functions—the definitions of the type and the interface functions are given immediately afterwards, just as they would be if they were not encapsulated as an **abstype**. This enforces the intention that type information (in the signature) should be separated from implementation information (in the subsequent function definitions).

# ## 7.1 Simple abstract type definition and usage

The following example shows how the natural numbers (that is, the non-negative integers) can be considered as an **abstype** package, consisting of a numeric type together with frequently required associated functions. This package would typically be used to manipulate anything for which a negative representation would be meaningless, "prices" and "quantities" being two frequent cases.

It should be noted that the number of functions in the package is limited to mimic those provided by the built-in arithmetic and relational operators; as with the built-in types, there is no need to provide functions for every possible user-specified operation involving natural numbers.<sup>3</sup> The functions that are provided are often known as _primitives_ because they can be considered the raw building blocks for the type.

# ### Abstract type definition

```
|| abstype nat specification

abstype nat
with
makeNat :: num -> nat
natEqual :: nat -> nat -> bool
natLess :: nat -> nat -> bool
|| similarly for the other comparison operators

natMinus :: nat -> nat -> nat
natPlus :: nat -> nat -> nat
|| similarly for the other arithmetic operators

natDisplay :: nat -> num
```

<sup>3</sup>See Section 7.4 for guidelines on which functions should be packaged.