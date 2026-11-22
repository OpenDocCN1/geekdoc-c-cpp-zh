# EXAMPLE 2.7

Consider the expression

z - (a + b / 2) + w * -y

containing type int variables only. The parenthesized expression (a + b / 2) is evaluated first (rule a) beginning with b / 2 (rule b). Once the value of b / 2 is determined, it can be added to a to obtain the value of (a + b / 2). Next, y is negated (rule b). The multiplication operation can now be performed (rule b) and the value for w * -y is determined. Then, the value of (a + b / 2) is subtracted from z (rule c). Finally, this result is added to w * -y. The evaluation tree and step-by-step evaluation for this expression are shown in Fig. 2.12.

# Writing Mathematical Formulas in C

You may encounter two problems in writing a mathematical formula in C. First, multiplication often can be implied in a formula by writing the two items to be multiplied next to each other, for example, a bc. In C, however, you must always use the * operator to indicate multiplication, as in a = b * c;

The other difficulty arises in formulas with division. We normally write the numerator and the denominator on separate lines:

m = \frac{y - b}{x - a}

# FIGURE 2.12
Evaluation Tree and Evaluation for
z - (a + b / 2) + w * -y

![](bbox=[0.255, 0.595, 0.915, 0.905])