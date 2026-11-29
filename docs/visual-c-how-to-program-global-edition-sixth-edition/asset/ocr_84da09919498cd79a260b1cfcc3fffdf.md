6.1 Introduction
6.2 Essentials of Counter-Controlled Iteration
6.3 for Iteration Statement
6.3.1 A Closer Look at the for Statement's Header
6.3.2 General Format of a for Statement
6.3.3 Scope of a for Statement's Control Variable
6.3.4 Expressions in a for Statement's Header Are Optional
6.3.5 Using Floating-Point Arithmetic Expressions in a for Statement's Header
6.3.6 Using a for Statement to Control the Validation of the Statement's Body
6.3.7 UML Activity Diagram for the for Statement
6.4 Examples Using the for Statement
6.5 App: Summing Even Integers
6.6 App: Compound-Interest Calculations
6.6.1 Performing the Interest Calculations with Math Method pow
6.6.2 Formatting with Field Widths and Alignment
6.6.3 Caution: Do Not Use float or double for Monetary Amounts

6.7 do...while Iteration Statement
6.8 switch Multiple-Selection Statement
6.8.1 Using a switch Statement to Count A, B, C, D and F Grades
6.8.2 switch Statement UML Activity Diagram
6.8.3 Notes on the Expression in Each Case of a switch
6.9 Class AutoPolicy Case Study: strings in switch Statements
6.10 break and continue Statements
6.10.1 break Statement
6.10.2 continue Statement
6.11 Logical Operators
6.11.1 Conditional AND (&&) Operator
6.11.2 Conditional OR (||) Operator
6.11.3 Short-Circuit Evaluation of Complex Conditions
6.11.4 Boolean Logical AND (&) and Boolean Logical OR (|) Operators
6.11.5 Boolean Logical Exclusive OR (^) Operator
6.11.6 Logical Negation (!) Operator
6.11.7 Logical Operators Example
6.12 Structured Programming Summary
6.13 Wrap-Up

Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises | Making-a-Difference Exercises

# 6.1 Introduction

This chapter continues our presentation of structured-programming theory and principles by introducing all but one of C#'s remaining control statements. We demonstrate C#'s for, do...while and switch statements. Through examples using while and for, we explore the essentials of counter-controlled iteration. We use a switch statement to count the number of A, B, C, D and F grade equivalents in a set of numeric grades entered by the user. We introduce the break and continue program-control statements. We discuss C#'s logical operators, which enable you to combine simple conditions in control statements. Finally, we summarize C#'s control statements and the proven problem-solving techniques presented in this chapter and Chapter 5.

# 6.2 Essentials of Counter-Controlled Iteration

This section uses the while iteration statement introduced in Chapter 5 to formalize the elements of counter-controlled iteration: