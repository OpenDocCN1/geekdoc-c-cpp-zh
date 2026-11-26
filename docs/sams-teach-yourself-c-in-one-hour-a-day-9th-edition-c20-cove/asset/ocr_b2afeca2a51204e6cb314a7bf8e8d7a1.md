In learning about loops, you saw how to use `while`, `do...while`, and `for` constructs. You learned how to make the loops iterate endlessly to create infinite loops and to use `continue` and `break` to better control them. Last but not the least, you learned about `goto`—but were warned against using it due to its ability to create code that cannot be understood.

# Q&A

Q. What happens if I omit a `break` in a `switch-case` statement?

A. The `break` statement enables program execution to exit the `switch` construct. Without it, execution continues evaluating the following `case` statements.

Q. How do I exit an infinite loop?

A. Use `break` to exit a loop. Alternatively, use `return` to exit the function module.

Q. My `while` loop looks like `while(Integer)`. Does the `while` loop execute when `Integer` evaluates to -1?

A. Ideally, a `while` expression should evaluate to a Boolean value `true` or `false`, `false` is `0`. A condition that does not evaluate to `0` is considered to evaluate to `true`. Because `-1` is not `0`, the `while` condition evaluates to `true`, and the loop is executed. If you want the loop to be executed only for positive numbers, you can use the expression `while(Integer>0)`. This rule is true for all conditional statements and loops.

Q. Is there an empty while loop equivalent to `for(;;)`?

A. No, `while` always needs an accompanying conditional expression.

Q. I changed a `do...while(exp);` to a `while(exp);` by copying and pasting. Should I anticipate any problems?

A. Yes, big ones! `while(exp);` is already a valid yet empty `while` loop due to the null statement (the semicolon) following the `while`, even if it is followed by a statement block. The statement block in question is executed once—but outside of the loop. Exercise caution when copying and pasting code.

# Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered as well as exercises to provide you with experience using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before continuing to the next lesson.

# Quiz

+   1. Why should you bother to indent code within statement blocks, nested `if`s, and nested loops when it compiles even without indentation?
+   2. You can implement a quick fix using `goto`. Why would you want to avoid it?
+   3. Is it possible to write a `for` loop where the counter decrements? How would it look?