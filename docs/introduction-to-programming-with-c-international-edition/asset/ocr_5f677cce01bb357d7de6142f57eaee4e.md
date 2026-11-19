A `for` loop in (a) in the next figure can generally be converted into the `while` loop in (b) except in certain special cases (see Check Point 5.24 for such a case).

```
for (initial-action;
 loop-continuation-condition;
 action-after-each-iteration)
{
 // Loop body;
}
```

Equivalent

```
initial-action;
while (loop-continuation-condition)
{
 // Loop body;
 action-after-each-iteration;
}
```

Use the loop statement that is most intuitive and comfortable for you. In general, a `for` loop may be used if the number of repetitions is known in advance, as, for example, when you need to display a message 100 times. A `while` loop may be used if the number of repetitions is not fixed, as in the case of reading the numbers until the input is 0. A `do-while` loop can be used to replace a `while` loop if the loop body has to be executed before the continuation condition is tested.

![](bbox=[0.16, 0.39, 0.2, 0.43])

# Caution

Adding a semicolon at the end of the `for` clause before the loop body is a common error, as shown below. In (a), the semicolon signifies the end of the loop prematurely. The loop body is actually empty, as shown in (b). (a) and (b) are equivalent.

```
for (int i = 0; i < 10; i++);
{
 cout << "i is " << i << endl;
}
```

```
for (int i = 0; i < 10; i++) { };
 cout << "i is " << i << endl;
}
```

Similarly, the loop in (c) is also wrong. (c) is equivalent to (d).

```
int i = 0;
while (i < 10);
{
 cout << "i is " << i << endl;
 i++;
}
```

```
int i = 0;
while (i < 10) { };
 cout << "i is " << i << endl;
 i++;
}
```

In the case of the `do-while` loop, the semicolon is needed to end the loop.

```
int i = 0;
do
{
 cout << "i is " << i << endl;
 i++;
} while (i < 10);
```