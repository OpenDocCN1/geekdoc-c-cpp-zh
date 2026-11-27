```
cout << "Your grade is "; if (score < 60) "Fail" : "Pass";
```

If you were to use an if/else statement, this statement would be written as follows:

```
if (score < 60)
    cout << "Your grade is: Fail";
else
    cout << "Your grade is: Pass";
```

NOTE: The parentheses are placed around the conditional expression because the << operator has higher precedence than the ?: operator. Without the parentheses, just the value of the expression score < 60 would be sent to cout.

# Checkpoint

# 4.31 Rewrite the following if/else statements as conditional expressions.

+   A)
+   if (x > y)
+       max = x;
+   else
+       max = y;
+   
+   B)
+   if (temp > 65)
+       has_coat = true;
+   else
+       population = has + 2;
+   
+   C)
+   if (score > 60)
+       wage = 4.5;
+   else
+       wage = 1;
+   
+   D)
+   if (count > 0)
+       cout << "The result is positive";
+   else
+       cout << "The result is negative";