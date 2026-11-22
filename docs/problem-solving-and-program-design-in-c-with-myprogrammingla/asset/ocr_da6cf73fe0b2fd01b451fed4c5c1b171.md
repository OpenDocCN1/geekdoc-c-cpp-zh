identifies smp and 1gp as input/output parameters because the function uses the current actual argument values as inputs and may return new values.

During the execution of the second call

```
order(&num1, &num3);
```

the formal parameter smp contains the address of the actual argument num1, and the formal parameter 1gp contains the address of the actual argument num3. Testing the condition

```
(*smp > *1gp)
```

causes both of these pointers to be followed, resulting in the condition

```
(7.5 > 5.5)
```

which evaluates to true. Executing the first assignment statement in the true task,

```
temp = *smp;
```

causes the 7.5 to be copied into the local variable temp. Figure 6.8 shows us a snapshot of the values in memory immediately after execution of this assignment statement.

Execution of the next assignment statement,

```
*smp = *1gp;
```

would cause the 7.5 in the variable pointed to by smp to be replaced by 5.5, the value of the variable pointed to by 1gp. The final assignment statement,

```
*1gp = temp;
```

copies the contents of the temporary variable (7.5) into the variable pointed to by 1gp. This completes the swap of values.

# FIGURE 6.8
Data Areas After
temp = *smp;
During Call
order (&num1,
&num3) ;

![](bbox=[0.4, 0.64, 0.8, 0.9])