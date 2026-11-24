know that this adds 1 to the value of the variable x. And as you have just seen, if x is a pointer to an array, this sets x to point to the next element of the array.

You can use the increment and decrement operators in expressions where other operators also appear. In such cases, it becomes important to know more precisely how these operators work.

Whenever you used the increment and decrement operators, you always placed them before the variables that were being incremented or decremented. So to increment a variable i, you simply wrote the following

```
++i;
```

You can also place the increment operator after the variable, like so:

```
i++;
```

Both expressions are valid, and both achieve the same result—incrementing the value of i. In the first case, where the ++ is placed before its operand, the increment operation is more precisely identified as a pre-increment. In the second case, where the ++ is placed after its operand, the operation is identified as a post-increment.

The same discussion applies to the decrement operator. So the statement

```
--i;
```

technically performs a pre-decrement of i, whereas the statement

```
i--;
```

performs a post-decrement of i. Both have the same net result of subtracting 1 from the value of i.

When the increment and decrement operators are used in more complex expressions, the distinction between the pre- and post- nature of these operators is realized.

Suppose that you have two integers, called i and j. If you set the value of i to 0 and then write the statement

```
j = ++i;
```

the value assigned to j is 1—not 0, as you might expect. In the case of the pre-increment operator, the variable is incremented before its value is used in an expression. Therefore, in the previous expression, the value of i is first incremented from 0 to 1 and then its value is assigned to j, as if the following two statements had been written instead:

```
++i;
j = i;
```

If you use the post-increment operator in the statement

```
j = i++;
```