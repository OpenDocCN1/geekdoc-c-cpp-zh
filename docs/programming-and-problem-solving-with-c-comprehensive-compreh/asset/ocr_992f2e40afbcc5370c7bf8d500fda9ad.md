```
value[counter] = 5;
if (value[number+1] % 10 != 0)
.
.
.
```

In the first statement, 5 is stored into an array component. If **counter** is 0, 5 is stored into the first component of the array. If **counter** is 1, 5 is stored into the second place in the array, and so forth.

In the second statement, the expression **number+1** selects an array component. The specific array component accessed is divided by 10 and checked to see if the remainder is nonzero. If **number+1** is 0, we are testing the value in the first component; if **number+1** is 1, we are testing the second-place value; and so on. **FIGURE 11.3** shows the index expression as a constant, a variable, and a more complex expression.

![](bbox=[0.19, 0.385, 0.81, 0.745])

FIGURE 11.3 An Index as a Constant, a Variable, and an Arbitrary Expression

In earlier chapters, we saw how the **string** class allows us to access an individual character within a string: