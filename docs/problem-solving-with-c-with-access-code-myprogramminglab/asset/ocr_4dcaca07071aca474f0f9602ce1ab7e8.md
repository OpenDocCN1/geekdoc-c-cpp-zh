3. The expression 2 < x < 3 is legal. It does not mean (2 < x)&&(x < 3) as many would wish. It means (2 < x) < 3. Since (2 < x) is a Boolean expression, its value is either true or false, which converts to 1 or 0, so that 2 < x < 3 is always true. The output is "true" regardless of the value of x.

4. No. The Boolean expression j > 0 is false (j was just assigned -1). The && uses short-circuit evaluation, which does not evaluate the second expression if the truth value can be determined from the first expression. The first expression is false, so the entire expression evaluates to false without evaluating the second expression. So, there is no division by zero.

5. Start
Hello from the second if.
End
Start again
End again

+   6. large

+   7. small

+   8. medium

9. Start
Second Output
End

10. The statements are the same whether the second Boolean expression is (x > 10) or (x > 100). So, the output is the same as in Self-Test Exercise 9.

11. Start
100
End

12. Both of the following are correct:

if (n < 0)
    cout << n << " is less than zero.\\n";
else if ((0 < n) && (n < 100))
    cout << n << " is between 0 and 100 (inclusive).\\n";
else if (n > 100)
    cout << n << " is larger than 100.\\n";

and

if (n < 0)
    cout << n << " is less than zero.\\n";