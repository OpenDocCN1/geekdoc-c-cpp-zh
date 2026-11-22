Also notice that in line 20 we did not declare val as a reference variable (there is no ampersand written in front of the variable’s name). Because the loop is simply displaying the array elements, and does not need to change the array’s contents, there is no need to make val a reference variable.

# The Range-Based for Loop versus the Regular for Loop

The range-based for loop can be used in any situation where you need to step through the elements of an array, and you do not need to use the element subscripts. It will not work, however, in situations where you need the element subscript for some purpose. In those situations, you need to use the regular for loop.

> NOTE: You can use the auto key word with a reference range variable. For example, the code in lines 12 through 16 in Program 12 could have been written like this:
> for (auto &val : numbers)
> {
>     cout << "Enter an integer value: ";
>     cin >> val;
> }

# Processing Array Contents

CONCEPT: Individual array elements are processed like any other type of variable.

Processing array elements is no different than processing other variables. For example, the following statement multiplies hours[3] by the variable rate:

```
pay = hours[3] * rate;
```

And the following are examples of pre-increment and post-increment operations on array elements:

```
int score[5] = {7, 8, 9, 10, 11};
++score[2]; // Pre-increment operation on the value in score[2]
score[4]++; // Post-increment operation on the value in score[4]
```

> NOTE: When using increment and decrement operators, be careful not to confuse the subscript with the array element. For example, the following statement decrements the variable count, but does nothing to the value in amount[count]:
> amount[count]--;
> To decrement the value stored in amount[count], use the following statement:
> amount[count]--;