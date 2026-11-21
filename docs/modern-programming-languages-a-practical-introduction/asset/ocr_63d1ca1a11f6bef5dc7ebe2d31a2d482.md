The operations allowed for a subtype usually include all the operations permitted on the supertype. In addition, further operations can be defined that make sense only on the subtype. For example, if an integer is one of the digits then it can be converted to a single character. So in Pascal we could define a new function like this:

```
function toChar(X: Digit) : Char;
```

This is an important little meditation: A subtype is a subset of the values, but it can support a *superset* of the operations. This is a key idea of object-oriented languages. In object-oriented languages, a class is like a constructed type that includes both data and operations on that data, bundled together. A subclass is a subtype. It includes a subset of the objects of the superclass type, but supports a superset of the operations. We will see much more about object-oriented languages starting in Chapter 13.

# Function Types

For any two sets A and B, the mathematical notation A -> B refers to the set of all functions with inputs from the set A (the *domain* of the function) and outputs from the set B (the *range* of the function). Most programming languages have a similar idea of function types, types that specify the function's domain and range. The following C example declares a function whose input is a pair of characters and whose output is a single integer:

```
int f(char a, char b) {
 return a==b;
 }
```

Note that the domain of the function f is actually a pair. C does not support such pure tuple types in general, but like many languages it does rely on them in the special case of parameter lists.

Here is a similar example in ML:

```
fun f (a : char, b : char) = (a = b);
```

The type that ML infers for this function is char * char -> bool. This type looks almost exactly like the mathematical function type—the set of functions whose input is a pair of characters and whose output is a boolean value.

Languages differ widely in the kinds of operations they support for functions (beyond simple function calls). Can you store a function in a variable? How about an array element? Can you pass a function value as a parameter? How about