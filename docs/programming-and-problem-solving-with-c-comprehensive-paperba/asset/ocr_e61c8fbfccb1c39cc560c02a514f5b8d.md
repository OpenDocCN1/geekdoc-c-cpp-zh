+   2. If the loop is an event-controlled loop whose body should execute at least once, a Do-While statement is appropriate.
+   3. If the loop is an event-controlled loop and nothing is known about the first execution, use a While statement.
+   4. When in doubt, use a While statement.
+   5. An infinite loop with Break statements sometimes clarifies the code but more often reflects an undisciplined loop design. Use it only after careful consideration of While, Do-While, and For.

Bear in mind that most programmers, when encountering a For statement in the code, expect the loop to be purely count controlled. Using a For statement to implement an event-controlled loop leads to tricky code and is to be avoided.

**QUICK CHECK**
7.5.1 If a problem calls for a pure count-controlled loop, would you use a While, a Do-While, or a For statement to implement the loop? (pp. 322–323)

# 7.6 Additional C++ Operators

C++ has a rich, sometimes bewildering, variety of operators that allow you to manipulate values of the simple data types. Operators you have learned about so far include the assignment operator (=), the arithmetic operators (+, -, *, /, %), the increment and decrement operators (++, --), the relational operators (==, !=, <, <=, >, >=), and the logical operators (!, &&, ||). In certain cases, a pair of parentheses is also considered to be an operator—namely, the function call operator,

```
ComputeSum(x, y);
```

and the type cast operator,

```
y = float(someInt);
```

C++ also has many specialized operators that are seldom found in other programming languages. Here is a table of these additional operators. As you inspect the table, don't panic—a quick scan will do.

| Operator | Remarks |
|---|---|
| Combined Assignment Operators | |
| += | Add and assign |
| -= | Subtract and assign |
| *= | Multiply and assign |
| /= | Divide and assign |