# # MATTERS OF STYLE Naming Value-Returning Functions

In Chapter 8, we said that it's good style to use imperative verbs when naming void functions. The reason for this preference is that a call to a void function is a complete statement and should look like a command to the computer:

```
PrintResults(a, b, c);
DoThis();
DoThat();
```

This naming scheme, however, doesn't work well with value-returning functions. A statement such as

```
z = 6.7 * ComputeMaximum(d, e, f);
```

sounds awkward when you read it aloud: "Set z equal to 6.7 times the compute maximum of d, e, and f."

With a value-returning function, the function call represents a value within an expression. Things that represent values, such as variables and value-returning functions, are best given names that are nouns or, occasionally, adjectives. See how much better this statement sounds when you pronounce it out loud:

```
z = 6.7 * Maximum(d, e, f);
```

You would read this as "Set z equal to 6.7 times the maximum of d, e, and f." Other names that suggest values rather than actions include SquareRoot, Cube, Factorial, StudentCount, SumOfSquares, and SocialSecurityNum. As you see, they are all nouns or noun phrases.

Boolean value-returning functions (and variables) are often named using adjectives or phrases beginning with Is. Here are a few examples:

```
while (Valid(m, n))
if (Odd(n))
if (IsTriangle(s1, s2, s3))
```

When you are choosing a name for a value-returning function, try to stick with nouns or adjectives so that the name suggests a value, not a command to the computer.

# ## Interface Design and Side Effects

The interface to a value-returning module is designed in much the same way as the interface to a void module. We simply write down a list of what the module needs and what it must return. Because value-returning modules return only one value, there is only one item labeled "Out" in the list: the module return value. Everything else in the list is labeled "In," and there aren't any items labeled "In/Out."

Returning more than one value from a value-returning module (by modifying the caller's arguments) is a side effect and, as such, should be avoided. If your interface design calls for multiple values to be returned, then you should use a void function instead of a value-returning function.