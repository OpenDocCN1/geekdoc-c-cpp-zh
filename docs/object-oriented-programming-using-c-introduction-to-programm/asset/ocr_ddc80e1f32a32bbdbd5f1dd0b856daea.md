# CHAPTER THREE

```
if (quiz1 == 'P' || A statement evaluated to be false)
    cout << "Pass" << endl;
else
    cout << "Fail" << endl;
```

In this evaluation, because the student passed quiz1, the entire if statement is determined to be true, and "Pass" is displayed—a result that is contrary to the intention.

As you can do with arithmetic expressions, you can override the ordinary precedence of logical expressions by using parentheses. For example, Figure 3-31 shows code that will correctly determine who passes a course in which you must pass one of two quizzes and you must pass the final exam. Because of the parentheses surrounding the OR expression that evaluates the two quiz scores, that result is determined first. If the student has passed at least one of the quizzes, then, and only then, is the finalExam grade evaluated.

```
if ((quiz1 == 'P' || quiz2 == 'P') && finalExam == 'P')
    cout << "Pass" << endl;
else
    cout << "Fail" << endl;
```

Figure 3-31 Correct logic for passing a course in which you must pass one quiz and the final exam

Using parentheses to make your intentions more clear is never wrong. Even when an expression would be evaluated in the desired way without extra parentheses, adding them can help others to more easily understand your programs.

![](bbox=[0.05, 0.57, 0.8, 0.66])

+   1. If, when this code segment starts, h is 4, j is 2, and x is 9, then when it ends, h is 2.
+   2. If, when this code segment starts, h is 8, j is 9, and x is 12, then when it ends, h is 2.
+   3. If, when this code segment starts, h is 10, j is 13, and x is 14, then when it ends, h is 10.

# MAKING DECISIONS WITH STRUCTURE FIELDS

When you define a structure, and subsequently create objects that are instantiations of the structure, you use the individual structure's fields the same way you use variables of the same type. For example, you can use any numeric structure field in an arithmetic expression, or as part of the conditional test in a selection.