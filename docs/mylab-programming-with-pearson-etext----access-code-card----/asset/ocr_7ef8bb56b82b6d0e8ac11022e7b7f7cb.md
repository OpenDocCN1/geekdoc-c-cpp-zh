| 5.1 Introduction | 5.7 break and continue Statements |
| :--- | :--- |
| 5.2 Essentials of Counter-Controlled Repetition | 5.8 Logical Operators |
| 5.3 for Repetition Statement | 5.9 Confusing the Equality (==) and Assignment (=) Operators |
| 5.4 Examples Using the for Statement | 5.10 Structured Programming Summary |
| 5.5 do...while Repetition Statement | 5.11 Wrap-Up |
| 5.6 switch Multiple-Selection Statement | |

# ## 5.1 Introduction

In this chapter, we continue our presentation of structured programming by introducing C++’s remaining control statements. The control statements we study here and those you learned in Chapter 4 will help you build and manipulate objects. We continue our early emphasis on object-oriented programming that began with a discussion of basic concepts in Chapter 1 and extensive object-oriented code examples and exercises in Chapters 3–4.

In this chapter, we demonstrate the for, do...while and switch statements. Through short examples using while and for, we explore counter-controlled repetition. We expand the GradeBook class to use a switch statement to count the number of A, B, C, D and F grades in a set of letter grades entered by the user. We introduce the break and continue program control statements. We discuss the logical operators, which enable you to use more powerful conditional expressions. We also examine the common error of confusing the equality (==) and assignment (=) operators, and how to avoid it.

# ## 5.2 Essentials of Counter-Controlled Repetition

This section uses the while repetition statement to formalize the elements required to perform counter-controlled repetition:

+   1. the name of a control variable (or loop counter)
+   2. the initial value of the control variable
+   3. the loop-continuation condition that tests for the final value of the control variable (i.e., whether looping should continue)
+   4. the increment (or decrement) by which the control variable is modified each time through the loop.

The program in Fig. 5.1 prints the numbers from 1 to 10. The declaration in line 8 names the control variable (counter), declares it to be an unsigned int, reserves space for it in memory and sets it to an initial value of 1. Declarations that require initialization are executable statements. In C++, it’s more precise to call a variable declaration that also reserves memory a definition. Because definitions are declarations, too, we’ll use the term “declaration” except when the distinction is important.

Line 13 increments the loop counter by 1 each time the loop’s body is performed. The loop-continuation condition (line 10) in the while statement determines whether the value of the control variable is less than or equal to 10 (the final value for which the