The two basic forms of the if statement are easy to understand. However, the components of if statements devolve into considerable complexity. Here are some of the major options.

The conditional clause may consist of one basic condition, or it may be a compound condition consisting of two or more basic conditions that are joined by the operators && (AND), || (OR), and ! (NOT). Note that the OR operator does not have the same meaning as the English word “or.” This will be explained more fully below.

The basic conditions may be either expressions to be evaluated or calls to functions. There are abbreviated basic conditions, and assignments, and other nonconditional operations may occur within a conditional clause.

Be aware that the definition of true in C++ is not strictly Boolean because any nonzero value is considered to be true. By the way, a strictly Boolean variable may be declared simply as bool x, where x is a variable which is provided a value of either true or false.

To compound the complexity, if statements may be nested within the scopes of other if statements.

# 3.1.2 Operators and Operands in Simple Conditional Clauses

As with most other procedural programming languages, C++ contains the six basic conditional operators: greater than (>), less than (<), equals (==), greater than or equals