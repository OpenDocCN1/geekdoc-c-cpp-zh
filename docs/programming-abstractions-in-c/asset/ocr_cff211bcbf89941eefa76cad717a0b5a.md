Within the limits of double-precision arithmetic, the sum of one-half plus one-third plus one-sixth is closer to 0.999999999999999 than it is to 1.0. Worse still, the calculated value of the sum really is 1 and would show up as such if you were to test it in your program. At the end of the run, the value of the expression `sum < 1` would be `true`, and the value of `sum == 1` would be `false`. That result is all rather unsettling from a mathematical point of view.

Rational numbers are not subject to rounding errors because no approximations are involved. What's more, rational numbers are well understood as a mathematical concept with their own arithmetic rules, which are summarized in Figure 6-7. The problem is that C++ does not include rational numbers among its predefined types. To use rational numbers in C++, you have to define a new class to represent them.

# A strategy for defining new classes

When you work in object-oriented languages, designing new classes is the most important skill you need to master. As with much of programming, designing a new class is as much an art as it is a science. Developing effective class designs requires a strong sense of aesthetics and considerable sensitivity to the needs and desires of clients who will use those classes as tools. Experience and practice are the best teachers, but following a general design framework can help get you started along this path.

From my own experience, I've found that the following step-by-step approach is often helpful:

+   1. Think generally about how clients are likely to use the class. From the very beginning of the process, it is essential to remember that library classes are designed to meet the needs of clients and not for the convenience of the implementer. In a professional context, the most effective way to ensure that a new class meets those needs is to involve clients in the design process. At a minimum, however, you need to put yourself in the client role as you sketch the outlines of the class design.

| Addition | Multiplication |
| :--- | :--- |
| \(\frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}\) | \(\frac{a}{b} \times \frac{c}{d} = \frac{ac}{bd}\) |
| Subtraction | Division |
| \(\frac{a}{b} - \frac{c}{d} = \frac{ad - bc}{bd}\) | \(\frac{a}{b} \div \frac{c}{d} = \frac{ad}{bc}\) |