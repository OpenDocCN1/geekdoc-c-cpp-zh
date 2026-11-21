# QUICK QUESTION!

Sometimes files are not in the format that is desired. For example, a file `expresults.dat` has been created that has some experimental results, but the order of the values is reversed in the file:

```
4   53.4
3   44.3
2   90.0
1   55.5
```

How could we create a new file that reverses the order?

**Answer:** We can load from this file into a matrix, use the flipud function to "flip" the matrix up to down, and then save this matrix to a new file:

```
>> load expresults.dat
```

```
>> expresults
expresults =
  4.0000   53.4000
  3.0000   44.3000
  2.0000   90.0000
  1.0000   55.5000
```

```
>> correctorder = flipud(expresults)
correctorder =
  1.0000   55.5000
  2.0000   90.0000
  3.0000   44.3000
  4.0000   53.4000
>> save neworder.dat correctorder -ascii
```

# 2.7 USER-DEFINED FUNCTIONS THAT RETURN A SINGLE VALUE

We have already seen the use of many functions in MATLAB. We have used many built-in functions such as `sin`, `fix`, `abs`, and `double`. In this section, **user-defined functions** will be introduced. These are functions that the programmer defines, and then uses, in either the Command Window or in a script.

There are several different types of functions. For now, we will concentrate on the kind of function that calculates and returns a single result, much like built-in functions such as `sin` and `abs`. Other types of functions will be introduced in Chapter 6.

First, let us review some of what we already know about functions, including the use of built-in functions. Although, by now, the use of these functions is straightforward, explanations will be given in some detail here to compare and contrast to the use of user-defined functions.

The `length` function is an example of a built-in function that calculates a single value; it returns the length of a vector. As an example,

```
length(vec)
```

is an expression that represents the number of elements in the vector `vec`. This expression could be used in the Command Window or in a script. Typically, the value returned from this expression might be assigned to a variable:

```
>> vec = 1:3:10;
>> lv = length(vec)
lv =
  4
```