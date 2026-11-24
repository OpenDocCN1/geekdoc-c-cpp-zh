+   a. switch(expr); //<switch body is a null statement
+   b. switch(expr) //<switch body consisting of two function call statements
+   {
+   printf("Two expression statements");
+   printf("This is valid");
+   }
+   c. switch(expr) //<switch body has a labeled statement, but the labeled
+   // statement is an identifier labeled statement and not a case labeled
+   // or a default labeled statement
+   {
+   lab:
+   printf("This is also valid");
+   goto lab;
+   }

# 15. Can case labeled or default labeled statement exist outside the switch body?

No, case labeled statements or default labeled statements can appear only inside the switch body. Placing case labeled statements or default labeled statements outside the switch body leads to 'Case/ Default outside of switch' compilation error.

# 16. Why does the following piece of code gives an error on compilation?

```
main()
{
int exp=2;
switch(exp)
{
case 1:
int j=2;
printf("The value of j in case 1 is %d\n",j);
case 2:
printf("The value of j in case 2 is %d\n",j);
}
}
```

This compilation error is due to the fact that the placement of the definition statement associated with a case or default label is illegal unless it is placed within a statement block. The placement of the definition statement within a statement block is mandatory because if the definition is not enclosed within a statement block, the defined identifier would be visible (i.e. can be used) across the case labels, but is initialized only if the case label within which it is defined is executed. The presence of the statement block ensures that the name is initialized whenever it is visible. In the given piece of code, int j=2; is not placed within a statement block. Hence, there is a compilation error. The compilation error can removed by placing int j=2; within a statement block.

Forward Reference: Visibility and scope (Chapter 8).

# 17. I have tried to rectify the problem in the code mentioned in the previous question. Does the following piece of code compile successfully?

```
main()
{
int exp=2;
switch(exp)
```