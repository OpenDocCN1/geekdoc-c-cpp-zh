# EXAMPLE 7.6 Using MATLAB for Root Location

Problem Statement. Use the MATLAB function fzero to find the roots of
f(x) = x^10 - 1
within the interval x_l = 0 and x_u = 4. Obviously two roots occur at -1 and 1. Recall that in Example 5.6, we used the false-position method with initial guesses of 0 and 1.3 to determine the positive root.

Solution. Using the same initial conditions as in Example 5.6, we can use MATLAB to determine the positive root as in

```
>> x0=[0 1.3];
>> x=fzero(@(x) x^10-1,x0)
x =
   1
```

In a similar fashion, we can use initial guesses of -1.3 and 0 to determine the negative root,

```
>> x0=[-1.3 0];
>> x=fzero(@(x) x^10-1,x0)
x =
  -1
```

We can also employ a single guess. An interesting case would be to use an initial guess of 0,

```
>> x0=0;
>> x=fzero(@(x) x^10-1,x0)
x =
  -1
```

Thus, for this guess, the underlying algorithm happens to home in on the negative root. The use of optimset can be illustrated by using it to display the actual iterations as the solution progresses:

```
>> x0=0;
>> option=optimset('DISP','ITER');
>> x=fzero(@(x) x^10-1,x0,option)
```

| Func-count | x | f(x) | Procedure |
|---|---|---|---|
| 1 | 0 | -1 | initial |
| 2 | -0.0282843 | -1 | search |
| 3 | 0.0282843 | -1 | search |
| 4 | -0.04 | -1 | search |
| . | . | . | . |
| . | . | . | . |
| . | . | . | . |
| 21 | 0.64 | -0.988471 | search |
| 22 | -0.905097 | -0.631065 | search |