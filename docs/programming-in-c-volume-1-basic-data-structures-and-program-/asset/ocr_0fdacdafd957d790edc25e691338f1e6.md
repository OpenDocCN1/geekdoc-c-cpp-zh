# 3.7.2 Logical operations

# 3.7.2.1 Example of Relation Problem

Let us take a look at another relation problem. There is a triangle whose edges have lengths a, b, and c, respectively. We need to classify this triangle.

We need to check relations between edges and classify the triangle based on mathematical definitions. The equilateral triangle requires a = b and a = c, so we need to examine two conditions at the same time as shown in Figure 3.61.

| triangle | Condition | Analysis |
|---|---|---|
| Equilateral triangle | a==b and a==c | Determine whether both conditions are met. |
| Isosceles triangle | a==b or a==c or b==c | Determine whether at least one condition is met |
| Ordinary triangle | a+b>c and a+c>b and b+c>a | Determine whether all conditions are met |
| Non-triangle | Doesn't satisfy conditions of ordinary triangle | Determine the opposite of a condition |

Figure 3.61: Classification of triangles.

In summary, we need to determine whether multiple conditions are met at the same time or whether one of the conditions is met in practical problems. Sometimes, we need to consider the opposite of the conditions we have. Essentially, we need to compare multiple data relations, do logical reasoning, and determine whether conditions are met.

# 3.7.2.2. Definition of logical operations

Definition of logical operations and logical expressions are shown in Figure 3.62.

+   - A logical operation connects one or more conditions using logical operators and determine whether these conditions are met.
+   - A logical expression evaluates to a Boolean value (true of false).

+   - A logical expression is a statement that connects one or more expressions using logical operators and executes logical operations. We use logical expressions to express combination of multiple conditions in C.

Figure 3.62: Logical operations and logical expressions.

There are three logical operators, namely AND, OR, and NOT, whose usages are shown in Figure 3.63.