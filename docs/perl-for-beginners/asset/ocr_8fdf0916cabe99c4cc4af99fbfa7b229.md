and likewise $a -= $b means “reduce the value of $a by that of $b”, and so forth:

```
$a = 21;
$b = 3;
$a /= $b;
print $a;

7
```

Very often, the arithmetic operation consists of either adding or subtracting one; these operations can be further abbreviated to ++ and --:

```
$a = 20;
++ $a;
print $a;

21
```

(There is a subtle difference between ++ $a and $a ++, in terms of when the addition happens. A beginner is recommended always to put ++ or – before the variable to which it applies, in which case the addition or subtraction is carried out before the variable is used in any further operations.)

![](bbox=[0.11, 0.5, 0.93, 0.89])