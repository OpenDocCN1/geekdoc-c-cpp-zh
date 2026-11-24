# Syntax 4.2 for Statement

![](bbox=[0.24, 0.11, 0.89, 0.33])

> The for loop is used to iterate over the elements of a container.

The for loop can be used to iterate over the contents of any **container**, which is an object that contains or stores a collection of elements. Thus, a string is a container that stores the collection of characters in the string. In later chapters, we will explore other types of containers available in Python.

As you have seen in prior sections, count-controlled loops that iterate over a range of integer values are very common. To simplify the creation of such loops, Python provides the range function for generating a sequence of integers that can be used with the for loop. The loop

```
for i in range(1, 10) :   # i = 1, 2, 3, ..., 9
    print(i)
```

prints the sequential values from 1 to 9. The range function generates a sequence of values based on its arguments. The first argument of the range function is the first value in the sequence. Values are included in the sequence while they are less than the second argument. This loop is equivalent to the following while loop:

```
i = 1
while i < 10 :
    print(i)
    i = i + 1
```

Note that the ending value (the second argument to the range function) is not included in the sequence, so the equivalent while loop stops before reaching that value, too.

By default, the range function creates the sequence in steps of 1. This can be changed by including a step value as the third argument to the function:

```
for i in range(1, 10, 2) :   # i = 1, 3, 5, ..., 9
    print(i)
```

Now, only the odd values from 1 to 9 are printed. We can also have the for loop count down instead of up:

```
for i in range(10, 0, -1) :   # i = 10, 9, 8, ..., 1
    print(i)
```

Finally, you can use the range function with a single argument. When you do, the range of values starts at zero.

```
for i in range(10) :   # i = 0, 1, 2, ..., 9
    print("Hello")   # Prints Hello ten times
```