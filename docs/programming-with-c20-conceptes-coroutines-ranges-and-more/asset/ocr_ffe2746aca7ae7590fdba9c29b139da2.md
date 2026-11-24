![](bbox=[0.146, 0.088, 0.883, 0.292])

Figure 1.2: Parts of a requires-expression.

We are totally free when it comes to the qualifiers of these types. We can say that a requires-expression takes a const T& or a const T*. Well, we can even start entering the east and west const debate. Shaping these parameters helps us later when we refer to them in the body of a requires-expression which we will see in §1.12.1 on page 40.

Next in a requires-expression is the body, like with a function. This body comes with a requirement itself. It must contain at least one requirement.

> **The difference between a requires-clause and a requires-expression**
> 
> A requires-clause (3, C5) is a boolean expression. A requires-expression is more complicated. Much like we know it from noexcept. We can say that a function is noexcept, but we can also query whether a function is noexcept.
> We can see a requires-clause like an if that evaluates a boolean expression, and a requires-expression returns such a boolean value.

# 1.5 Requirement kinds in a requires-expression

The body of a requires-expression can use four different requirements:

+   - Simple requirement (SR)
+   - Nested requirement (NR)