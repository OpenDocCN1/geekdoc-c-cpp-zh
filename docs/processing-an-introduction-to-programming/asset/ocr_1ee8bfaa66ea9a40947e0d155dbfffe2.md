```
println(4 + 6);
println(8 - 3);
```

and run this program, Processing performs the addition and subtraction operations, and we see the following results in the console output:

```
10
5
```

# Integer Division

As we have learned, in Processing (as in most programming languages), any arithmetic operation in which both of the operands are int values always produces an int value. This includes division. However, we need to be careful when we perform division with int values.

To illustrate how Processing performs division with int values, it may be helpful to think of the kind of method you probably used when you first learned to do division in school, entirely with integers. For example, using this method to perform 16 ÷ 5, you begin with

![](bbox=[0.483, 0.371, 0.541, 0.391])

Next, you determine the largest number that can be multiplied by 5 without going over 16. This turns out to be 3. Thus, you multiply 5 by 3 to get 15. You then subtract 15 from 16 and discover that you have a remainder of 1.

![](bbox=[0.483, 0.471, 0.541, 0.521])

Thus, the answer to this division operation is “3 remainder 1.” You can write this answer in such a form as

![](bbox=[0.483, 0.571, 0.541, 0.621])

Integer division in Processing operates in a similar way. However, there is a key difference: in Processing, the remainder is of an integer division operation is essentially discarded. For example, the operation

```
16 / 5
```

produces 3 as its result. We can verify this by typing the following program into the Text Editor area of the Processing window:

```
println(16 / 5);
```

When we run this one-line program, we see the following output in the console:

```
3
```

On a calculator, we would get 3.2 as the result of this division operation. However, in Processing, whenever an int value does not evenly divide another int value, an int