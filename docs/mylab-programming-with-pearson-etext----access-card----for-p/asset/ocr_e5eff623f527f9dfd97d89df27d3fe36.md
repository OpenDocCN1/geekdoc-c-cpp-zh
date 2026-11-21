> When you come to a fork in the road, take it.
> 
> ATTRIBUTED TO YOGI BERRA

# INTRODUCTION

The order in which the statements in your program are performed is called **flow of control**. The **if-else** statement, the **while** statement, and the **do-while** statement are three ways to specify flow of control. This chapter explores some new ways to use these statements and introduces two new statements called the **switch** statement and the **for** statement, which are also used for flow of control. The actions of an **if-else** statement, a **while** statement, or a **do-while** statement are controlled by Boolean expressions. We begin by discussing Boolean expressions in more detail.

# PREREQUISITES

This chapter uses material from Chapter 2.

# 3.1 USING BOOLEAN EXPRESSIONS

> "Contrariwise," continued Tweedledee. "If it was so, it might be; and if it were so, it would be; but as it isn't, it ain't. That's logic."
> 
> LEWIS CARROLL, *Through the Looking-Glass*

# Evaluating Boolean Expressions

A **Boolean expression** is an expression that can be thought of as being *true* or *false* (that is, true if satisfied or false if not satisfied). Thus far you have used Boolean expressions as the test condition in **if-else** statements and as the controlling expression in loops, such as a **while** loop. However, a Boolean expression has an independent identity apart from any **if-else** statement or loop statement you might use it in. The C++ type **bool** provides you the ability to declare variables that can carry the values **true** and **false**.

A Boolean expression can be evaluated in the same way that an arithmetic expression is evaluated. The only difference is that an arithmetic expression uses operations such as +, *, /, and / and produces a number as the final result, whereas a Boolean expression uses relational operations such as == and < and Boolean operations such as &&, ||, and ! to produce one of the two values **true** and **false** as the final result. Note that ==, !, <, <=, and so forth operate on pairs of any built-in type to produce a Boolean value **true** or **false**.