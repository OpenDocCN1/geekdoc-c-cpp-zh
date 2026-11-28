# 4. Types

+   • The finite set of non-zero values of the form $s \times m \times 2^\epsilon$, where $s$ is 1 or $-1$, and $m$ and $\epsilon$ are determined by the particular floating point type: For `float`, $0 < m < 2^{24}$ and $-149 \leq \epsilon \leq 104$; for `double`, $0 < m < 2^{53}$ and $-1075 \leq \epsilon \leq 970$. Denormalized floating point numbers are considered valid non-zero values.

The `float` type can represent values ranging from approximately $1.5 \times 10^{-45}$ to $3.4 \times 10^{38}$ with a precision of 7 digits.

The `double` type can represent values ranging from approximately $5.0 \times 10^{-324}$ to $1.7 \times 10^{308}$ with a precision of 15 or 16 digits.

If one of the operands of a binary operator is of a floating point type, then the other operand must be of an integral type or a floating point type, and the operation is evaluated as follows:

+   • If one of the operands is of an integral type, then that operand is converted to the floating point type of the other operand.
+   
+   • Then, if either of the operands is of type `double`, the other operand is converted to `double`, the operation is performed using at least `double` range and precision, and the type of the result is `double` (or `bool` for the relational operators).
+   
+   • Otherwise, the operation is performed using at least `float` range and precision, and the type of the result is `float` (or `bool` for the relational operators).

The floating point operators, including the assignment operators, never produce exceptions. Instead, in exceptional situations, floating point operations produce zero, infinity, or NaN, as described below:

+   • If the result of a floating point operation is too small for the destination format, the result of the operation becomes positive zero or negative zero.
+   
+   • If the result of a floating point operation is too large for the destination format, the result of the operation becomes positive infinity or negative infinity.
+   
+   • If a floating point operation is invalid, the result of the operation becomes NaN.
+   
+   • If one or both operands of a floating point operation is NaN, the result of the operation becomes NaN.

Floating point operations may be performed with higher precision than the result type of the operation. For example, some hardware architectures support an “extended” or “long double” floating point type with greater range and precision than the `double` type, and implicitly perform all floating point operations using this higher precision type. Only at excessive cost in performance can such hardware architectures be made to perform floating point operations with *less* precision. Rather than require an implementation to forfeit