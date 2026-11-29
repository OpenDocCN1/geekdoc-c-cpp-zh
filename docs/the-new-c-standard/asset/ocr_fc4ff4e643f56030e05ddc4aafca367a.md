# 6.8.4.1 The if statement

# Constraints

The controlling expression of an if statement shall have scalar type.

# Commentary

Although the type _Bool was introduced in C99 the Committee decided that there was too much existing code to change the specification for the controlling expression type.

# C++

> 6.4p4 The value of a condition that is an expression is the value of the expression, implicitly converted to bool for statements other than switch: if that conversion is ill-formed, the program is ill-formed.

If only constructs that are available in C are used the set of possible expressions is the same.

# Other Languages

In many languages the controlling expression is required to have a boolean type. Languages whose design has been influenced by C can often allow the controlling expression to have scalar type.

# Coding Guidelines

The broader contexts in which readers need to comprehend controlling expression are discussed elsewhere.

This subsection concentrates on the form of the controlling expression.

The value of a controlling expression is used to make one of two choices. Values used in this way are generally considered to have a boolean role. Some languages require the controlling expression to have a boolean type and their translators enforce this requirement. Some coding guideline documents contain recommendations that effectively try to duplicate this boolean type requirement found in other languages. Recommendations based on type not only faces technical problems in their wording and implementation (caused by the implicit promotions and conversions performed in C), but also fail to address the real issues of developer comprehension and performance.

In the context of an if statement do readers of the source distinguish between expressions that have two possible values (i.e., boolean types), and expressions that may have more than two values being used in a context where an implicit test against zero is performed? Is the consideration of boolean roles a cultural baggage carried over to C by developers who have previously used them in other languages? Do readers who have only ever programmed in C make use of boolean roles, or do they think in terms of a test against zero? In the absence of studies of developer mental representations of algorithmic and source code constructs, it is not possible to reliably answer these questions. Instead the following discussion looks at the main issues involved in making use of boolean roles and making use of the implicit a test against zero special case.

A boolean role is not about the type of an expression (prior to the introduction of the type _Bool in C99, a character type was often used as a stand-in), but about the possible values an expression may have and how they are used. The following discussion applies whether a controlling expression has an integer, floating, or pointer type.

In some cases the top-level operator of a controlling expression returns a result that is either zero or one (e.g., the relational and equality operators). The visibility, in the source, of such an operator signals its boolean role to readers. However, in other cases (see Table 1763.2) developers write controlling expressions that do not contain explicit comparisons (the value of a controlling expression is implicitly compared against zero). What are the costs and benefits of omitting an explicit comparison? The following code fragment contains examples of various ways of writing a controlling expression:

```
1 if (flag) /* * 1 */
2 /* ... */
```