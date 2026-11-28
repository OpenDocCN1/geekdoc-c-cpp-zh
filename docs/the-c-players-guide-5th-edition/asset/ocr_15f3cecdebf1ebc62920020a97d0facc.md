# Speedrun

+   - Addition (+), subtraction (-), multiplication (*), division (/), and remainder (%) can all be used to do math in expressions: `int a = 3 + 2 / 4 * 6;`
+   - The + and - operators can also be used to indicate a sign (or negate a value): +3, -2, or -a.
+   - The order of operations matches the math world. Multiplication and division happen before addition and subtraction, and things are evaluated left to right.
+   - Change the order by using parentheses to group things you want to be done first.
+   - Compound assignment operators (+=, -=, *=, /=, %=) are shortcuts that adjust a variable with a math operation. `a += 3;` is the same as `a = a + 3;`
+   - The increment and decrement operators add and subtract one: `a++; b--;`
+   - Each of the numeric types defines special values for their ranges (`int.MaxValue`, `double.MinValue`, etc.), and the floating-point types also define `PositiveInfinity`, `NegativeInfinity`, and `NaN`.
+   - Integer division drops remainders while floating-point division does not. Dividing by zero in either system is bad.
+   - You can convert between types by casting: `int x = (int)3.3;`
+   - The `Math` and `MathF` classes contain a collection of utility methods for dealing with common math operations such as `Abs` for absolute value, `Pow` and `Sqrt` for powers and square roots, and `Sin`, `Cos`, and `Tan` for the trigonometry functions sine, cosine, and tangent, and a definition of pi (`Math.PI`)

Computers were built for math, and it is high time we saw how to make the computer do some basic arithmetic.

# OPERATIONS AND OPERATORS

Let's start by defining a few terms. An operation is a calculation that takes (usually) two numbers and produces a single result by combining them somehow. Each operator indicates