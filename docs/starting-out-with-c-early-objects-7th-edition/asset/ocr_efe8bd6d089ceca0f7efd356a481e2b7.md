```
11      }
12
13      else
14          // Not employed
15
16          if
17              cout << "You must be employed to qualify for the "
18                  << "special interest rate.\n";
19
20      }
21
22      return 0;
23  }
```

Program Output with Example Input Shown in Bold
Answer the following questions
with either Y for Yes or N for No.
Are you employed? [Y]Enter
Have you graduated from college in the past two years? [Y]Enter
You must be employed to qualify for the special interest rate.

Program Output with Other Example Input Shown in Bold
Answer the following questions
with either Y for Yes or N for No.
Are you employed? [Y]Enter
Have you graduated from college in the past two years? [N]Enter
You must have graduated from college in the past
two years to qualify for the special interest rate.

Program Output with Other Example Input Shown in Bold
Answer the following questions
with either Y for Yes or N for No.
Are you employed? [N]Enter
Have you graduated from college in the past two years? [Y]Enter
You must be employed to qualify for the special interest rate.

Let's take a closer look at this program. The `if` statement that begins on line 24 tests the expression `employed == Y`. If the expression is true, the inner `if` statement that begins on line 23 is executed. If the expression is false, the program jumps to line 33 and executes the statements in the outer `else` block instead.

When you are debugging a program with nested `if/else` statements, it's important to know which `if` statement each `else` goes with. The rule for matching each `else` with the proper `if` is this: An `else` goes with the closest previous `if` statement that doesn't already have its own `else`. This is easier to see when the statements are properly indented. Figure 3-15 shows how lines 24 through 37 of Program 3-11. It illustrates how