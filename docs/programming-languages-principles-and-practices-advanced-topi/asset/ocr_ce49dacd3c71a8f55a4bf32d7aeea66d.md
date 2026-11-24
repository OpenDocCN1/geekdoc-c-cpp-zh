(a) Which of these are legal in C/C++? For those that are legal, what is the value of x after each is executed?
(b) Which of these are legal in Java? For those that are legal, what is the value of x after each is executed?

# 9.31 Here is a legal switch-statement in C++:

```
int n = ...;
int q = (n + 3) / 4;
switch (n % 4)
{ case 0: do { n++;
case 3: n++;
case 2: n++;
case 1: n++;
} while (--q > 0);
}
```

Suppose that n has the value (a) 0; (b) 1; (c) 5; (d) 8. What is the value of n in each case after the execution of the above switch-statement? Can you state a general rule for the value of n after this code executes? If so, state it. If not, explain why not.

# 9.32 Describe the effect of the FORTRAN spaghetti code of Figure 9.9, Section 9.4. Write C/C++ statements without GOTOs that are equivalent to the FORTRAN code.

# 9.33 Clark (1973) humorously describes a “come from” statement as a replacement for the GOTO statement.

```
10 J = 1
11 COME FROM 20
12 PRINT *, J
STOP
13 COME FROM 10
20 J = J + 2
```

This sample program in FORTRAN syntax prints 3 and stops. Develop a description of the semantics of the COME FROM statement. What problems might a translator have generating code for such a statement?

# 9.34 C++ and Java loops are often written with empty bodies by placing all side effects into the tests, such as in the following two examples:

```
i = 0;
while (a[i++] != 0);

for (i = 0; a[i] != 0; i++);
```

(a) Are these loops equivalent?
(b) Are there any advantages or disadvantages to using this style of code? Explain.