affect the values stored in value1 and value2, which will remain as 10.5 and 15.5, respectively. The values produced by the casts are stored temporarily for use in the calculation and then discarded. Although both casts cause a loss of information, the compiler assumes that you know what you are doing with an explicit cast.

You can apply an explicit cast to any numeric type, but you should be conscious of the possibility of losing information. If you cast a value of type float or double to an integer type, you will lose the fractional part of the value, so if the value started out as less than 1.0, the result will be 0. If you cast a value of type double to type float, you will lose accuracy because a float variable has only 7-digit precision, whereas double variables maintain 15. Even casting between integer types provides the potential for losing data, depending on the values involved. For example, the value of an integer of type long long can exceed the maximum that you can store in a variable of type int, so casting from a long long value to type int may lose information.

In general, you should avoid casting as far as possible. If you find that you need a lot of explicit casts in your program, you should look at the structure of the program and the ways in which you have chosen data types to see whether you can eliminate, or at least reduce, the number of casts.

# Old-style Casts

Prior to the introduction of static_cast<> () (and the other casts: const_cast<> (), dynamic_cast<> (), and reinterpret_cast<> ()), which I’ll discuss later in the book) into C++, an explicit cast was written as:

```
(the_type_to_convert_to)expression
```

The result of expression is cast to the type between parentheses. For example, the statement to calculate strips_per_roll could be written:

```
strips_per_roll = (int) (rolllength / height); //Get number of strips in a roll
```

There are four different kinds of casts and the old-style casting syntax covers them all. Because of this, code using the old-style casts is more error-prone — it is not always clear what you intended, and you may not get the result you expected. Although you will still see the old style of casting used extensively (it’s still part of the language and you will see it in MFC code for historical reasons), I strongly recommend that you stick to using only the new casts.

# THE auto KEYWORD

You can use the auto keyword as the type of a variable in a definition statement and have its type deduced from the initial value you supply. Here are some examples:

```
auto n = 6; // Type is int
auto pi = 3.14159; // Type is double
auto x = 3.54; // Type is float
auto found = false; // Type is bool
```

In each of these cases, the type assigned to the variable you are defining is the same as that of the literal used as the initializer. Of course, when you use the auto keyword in this way, you must supply an initial value for the variable.