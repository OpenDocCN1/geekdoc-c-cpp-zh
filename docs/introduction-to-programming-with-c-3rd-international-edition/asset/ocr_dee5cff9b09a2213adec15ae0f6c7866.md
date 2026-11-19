# Key Terms

+   Boolean expression 92
+   bool data type 92
+   Boolean value 92
+   break statement 119
+   conditional operator 113
+   dangling else ambiguity 101
+   debugging 124
+   fall-through behavior 119
+   flowchart 94
+   operator associativity 123
+   operator precedence 122
+   selection statement 92
+   short-circuit operator 113
+   ternary operator 122

# CHAPTER SUMMARY

+   1. A **bool** type variable can store a **true** or **false** value.
+   
+   2. Internally, C++ uses 1 to represent **true** and 0 for **false**.
+   
+   3. If you display a **bool** value to the console, 1 is displayed if the value is **true** and 0 if the value is **false**.
+   
+   4. In C++, you can assign a numeric value to a **bool** variable. Any nonzero value evaluates to **true** and zero value evaluates to **false**.
+   
+   5. The relational operators (<, <=, ==, !=, >, >=) yield a Boolean value.
+   
+   6. The equality testing operator is two equal signs (==), not a single equal sign (=). The latter symbol is for assignment.
+   
+   7. **Selection statements** are used for programming with alternative courses of actions. There are several types of selection statements: **if** statements, two-way **if-else** statements, nested **if** statements, multi-way **if-else** statements, **switch** statements, and conditional expressions.
+   
+   8. The various **if** statements all make control decisions based on a **Boolean expression**. Based on the **true** or **false** evaluation of the expression, these statements take one of two possible courses.
+   
+   9. The Boolean operators &&, ||, and ! operate with Boolean values and variables.
+   
+   10. When evaluating p1 && p2, C++ first evaluates p1 and then evaluates p2 if p1 is **true**; if p1 is **false**, it does not evaluate p2. When evaluating p1 || p2, C++ first evaluates p1 and then evaluates p2 if p1 is **false**; if p1 is **true**, it does not evaluate p2. Therefore, && is referred to as the **conditional** or **short-circuit AND** operator, and || is referred to as the **conditional** or **short-circuit OR** operator.
+   
+   11. The **switch** statement makes control decisions based on a switch expression.
+   
+   12. The keyword **break** is optional in a **switch** statement, but it is normally used at the end of each case in order to skip the remainder of the **switch** statement. If the **break** statement is not present, the next **case** statement will be executed.
+   
+   13. The operators in expressions are evaluated in the order determined by the rules of parentheses, **operator precedence**, and **operator associativity**.