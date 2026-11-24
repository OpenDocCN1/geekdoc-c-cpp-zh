# 32. Compilation error (l-value required)

Explanation:
In the expression i++=j, the increment operator and the assignment operator are involved. The increment operator ++ has a higher precedence than the assignment operator and will get evaluated first. The result of evaluation of increment operator is an r-value. This r-value lies on the left side of the assignment operator and thus, leads to 'L-value required' error.

# 33. 100

Explanation:
The expression a>=5 evaluates to true. Hence, the expression <= b=100 gets evaluated. Value 100 is assigned to variable b and is printed by the next printf statement.

> In conditional expression E1?E2:E3, the sub-expression E1 is evaluated first. If it evaluates to a non-zero value (i.e. true), then E2 is evaluated and E3 is ignored. If E1 evaluates to zero (i.e. false), then E3 is evaluated and E2 is ignored.

# 34. 0 2 3 1

Explanation:
Rules to be followed:

+   1. The precedence of the logical AND operator (&&) is higher than the precedence of the logical OR (||) operator. The precedence of the logical AND operator and the logical OR operator is only used to parenthesize the expression involving them.
+   2. The logical AND operator (&&) and the logical OR operator (||) always guarantee left-to-right evaluation irrespective of their precedence.
+   3. If the first operand of the logical OR operator (||) evaluates to true, the second operand will not be evaluated, as TRUE || anything (true or false) is TRUE.
+   4. If the first operand of the logical AND operator (&&) evaluates to false, the second operand will not be evaluated, as FALSE && anything (true or false) is FALSE.

Expression |||++|++66++k will be treated as |||(++|++66++k) as the logical AND operator has a higher precedence than the logical OR operator. The logical AND and logical OR operator guarantee left-to-right execution. Hence, the expression |||(++|++66++k) is executed from left to right. The first operand of the logical operator (||), i.e. i is 0, i.e. false, hence, the second operand needs to be evaluated to determine the truth value of full expression. The sub-expression ++|++66++k starts evaluation. In sub-expression ++|++, is post-incremented. The sub-expression j++ evaluates to l and the value of j is incremented to Z. Since the first operand of the logical AND operator, i.e. j++ evaluates to (i.e. true), the second operand (i.e. ++k) needs to be evaluated. In sub-expression ++k, k is pre-incremented. The value of k is incremented first and then its value is used for the evaluation of expression. Thus, the value of k used for the evaluation of expression is 3. Therefore, 1&&3 turns out to be 1. Thus, the second operand of the logical OR operator is evaluated to 1. Hence, |||1 will be evaluated and turns out to be 1. The outcome is assigned to l. Therefore, the values are i=0, j=2, k=3, l=1.

# 35. 0 1 0

Explanation:
Since the logical AND operator is left-to right associative, the expression i=&&&66++k will be interpreted as i=((&&&66)++k. Recall Rule 4 mentioned in the previous answer. In the sub-expression &&&++, as the first operand of && operator, i.e. i is 0 (i.e. false), j++ will not be evaluated and the sub-