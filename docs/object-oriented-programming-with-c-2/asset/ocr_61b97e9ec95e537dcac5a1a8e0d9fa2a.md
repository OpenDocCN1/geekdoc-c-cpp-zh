```
d = -a + b * c;
e = (a + b) * c;
f = a * b / c;
g = a * (b / c);
cout << "\n-a + b * c = " << d << endl;
cout << "(a + b) * c = " << e << endl;
cout << "a * b / c = " << f << endl;
cout << "a * (b / c) = " << g << endl;
return 0;
}
```

# Input-Output:

a = 4 b = 6 c = 3

-a + b * c = 14
(a + b) * c = 30
a * b / c = 8
a * (b / c) = 8

# Explanation

In Program 4.3, the evaluation of the statement d = -a + b * c; proceeds as follows:

```
d = -4 + 6 * 3       The value of a, i.e., 4 gets negated since the operator unary – enjoys the highest priority.
= -4 + 18            The values of b and c, 6 and 3 respectively are multiplied since the arithmetic operator * is at the next higher level
= 14                 The intermediate results are added and the sum is then assigned to the variable d.
```

The evaluation of the statement e = (a + b) * c; proceeds as follows:

```
e = (a + b) * c
= (4 + 6) * 3        The sub-expression (4 + 6) gets evaluated first since it is enclosed within a pair of parentheses.
= 10 * 3
e = 30               10 and 3 are then multiplied to produce 30 which is then assigned to the variable e.
```

Note that in the above expression, even though the multiplication operator * is at a higher precedence level than that of the addition operator +, addition is performed first. This is because of the fact that the subexpression 4 + 6 is enclosed within a pair of parentheses.

The evaluation of the statement f = a * b / c; proceeds as follows:

```
f = a * b / c;
= 4 * 6 / 3          The subexpression 4 * 6 gets evaluated first to produce 24 since both * and / are at the same precedence level and the associativity of the operators is from left to right.
= 24 / 3
f = 8                24 is divided by 3 to produce 8, which is then assigned to the variable f.
```

Note that in the above expression, even though the multiplication operator * is at a higher precedence level than that of the addition operator +, addition is performed first. This is because of the fact that the