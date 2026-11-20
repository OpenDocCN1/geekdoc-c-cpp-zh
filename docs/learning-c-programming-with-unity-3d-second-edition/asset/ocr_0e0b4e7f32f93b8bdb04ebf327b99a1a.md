This can be modified by the ! not operator as with the previous == operations. This does the same thing to the operation as before.

```
bool greaterThan = !(0 > 3);
/*     ! not operator     */
Debug.Log("greaterThan: " + greaterThan);
// greaterThan:true
```

In contrast we can also use the < operator to see if the left operand is less than the right operand.

```
bool lessThan = (0 < 3);
Debug.Log("lessThan: " + lessThan);
// lessThan:true
```

As with the greater than operator the less than functions in the same way with the left value compared to the right value. What may be less expected is if the values are the same.

```
/* -5 -4 -3 -2 -1 ±0 +1 +2 +3 +4 +5     */
/*|----------------|----|----|----|----|*/
/*             3 vs 3 ?                 */
bool lessThan = (3 < 3);
Debug.Log("lessThan: " + lessThan);
// lessThan:false
bool greaterThan = (3 > 3);
Debug.Log("greaterThan: " + greaterThan);
// greaterThan:false
```

Both (3 < 3) and (3 > 3) are false. The result of the evaluations only checks if the values are greater or less than when making a comparison. If the values are equal, then the value of the operation is false. To check for greater than or equal to or for less than and equal to we use the >= and <= operators.

```
bool lessThanOrEqual = (3 <= 3);
Debug.Log("lessThanOrEqual:" + lessThanOrEqual);
// lessThanOrEqual:true
bool greaterThanOrEqual = (3 >= 3);
Debug.Log("greaterThanOrEqual:" + greaterThanOrEqual);
// greaterThanOrEqual:true
```

By changing the < and > to <= and >= the same check of 3 versus 3 returns true since the value evaluates as equal to. The < and >= operators combine the > or < and the == operators into a single operator. There are operators that enable further logical combinations.