# 3. Min/Max Templates

Write templates for the two functions min and max. min should accept two arguments and return the value of the argument that is the lesser of the two. max should accept two arguments and return the value of the argument that is the greater of the two. Design a single driver program that instantiates the templates with various data types.

# 4. Sequence Accumulation

# Write a function

```
T accumulate -> v
```

that forms and returns the "sum" of all items in the vector v passed to it. For example, if the vector v contains floating point numbers, then the numeric sum will be returned, and if T represents the STL string type, then the result of concatenation is returned.

NOTE: For any type T, the expression T() yields the value or object created by the default constructor for type T. If T() is the string class, then T() yields the empty string class. If T represents a numeric type such as int, then T() yields 0. Use this fact to initialize your "accumulator".

Test your function with a driver program that asks the user to enter 3 strings to compute the sum, and prints out the sum. The program than asks the user to enter 3 strings, prints out the sum, and prints the result.

# 5. Total Template

Write a template for a function called total. The function should keep a running total of