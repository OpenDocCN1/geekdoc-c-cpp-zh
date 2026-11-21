```
>> val = int32(val);
```

would change the type of the variable to int32, but would not change its value.
Here is another example using two different variables.

```
>> num = 6 + 3;
>> numi = int32(num);
>> who
Name        Size            Bytes  Class     Attributes
num         1x1             8      double
numi        1x1             4      int32
```

One reason for using an integer type for a variable is to save space in memory.

# QUICK QUESTION!

What would happen if you go beyond the range for a particular
type? For example, the largest integer that can be stored in int8
is 127, so what would happen if we type cast a larger integer to
the type int8? >> int8(200)

the lowest value in the range, its value would be –128. This is an
example of what is called saturation arithmetic

```
>> int8(200)
ans =
127
>> int8(-130)
ans =
-128
```

Answer: The value would be the largest in the range, in this
case 127. If we instead use a negative number that is smaller than

# PRACTICE 1.3

+   - Calculate the range of integers that can be stored in the types uint16 and int16. Use intmin and
+   intmax to verify your results.
+   - Enter an assignment statement and view the variable type in the Workspace Window. Then,
+   change its type and view it again.

# 1.4.6 Random numbers

When a program is being written to work with data, and the data are not yet
available, it is often useful to test the program first by initializing the data vari-
ables to random numbers. There are several built-in functions in MATLAB that
generate random numbers, some of which will be illustrated in this section.

Random number generators or functions are not truly random. Basically, the
way it works is that the process starts with one number, which is called a seed.
Frequently, the initial seed is either a predetermined value or it is obtained