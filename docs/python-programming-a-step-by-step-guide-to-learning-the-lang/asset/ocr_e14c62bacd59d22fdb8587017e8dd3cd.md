# 5.6.4 Python String Operations

In Python, there are several built-in operations that can be performed on strings, such as concatenation, repetition, and comparison.

String concatenation is the process of joining two or more strings together. This can be done using the + operator, or the join() method. String repetition is the process of repeating a string a certain number of times. This can be done using the * operator. String comparison is the process of comparing two strings to see if they are equal, or if one comes before the other in lexicographic order. This can be done using the ==, !=, >, <, >=, and <= operators.

Here is a single Python program that demonstrates some of these string operations:

```
# Concatenation
s1 = "Hello"
s2 = "World"
s3 = s1 + ", " + s2 + "!"
print(s3) # "Hello, World!"
# Repetition
s4 = "Python "
s5 = s4 * 3
print(s5) # "Python Python Python "
# Comparison
s6 = "Python"
s7 = "python"
print(s6 == s7) # False
print(s6 != s7) # True
print(s6 > s7) # True
print(s6 < s7) # False
# Using join method
s8 = " - ".join(["Hello", "World"])
print(s8) # "Hello World"
```