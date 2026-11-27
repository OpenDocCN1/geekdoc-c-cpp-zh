Hence, doing the required matrix multiplication, we find that

```
A^{20} = QD^{20}Q^{-1} = 2^{19} \begin{bmatrix} -1 & 3 \\ -1 & 1 \end{bmatrix}
```

Remarkably, the final answer only involves real numbers.

Having done this work and having arrived at an answer, let us step back to ask whether we can be confident that our answer is correct. Since \(A = QDQ^{-1}\), \(A^2\) should equal

```
(QDQ^{-1})(QDQ^{-1}) = QD(Q^{-1}Q)DQ^{-1} = QDIDQ^{-1} = QD^2Q^{-1}
```

We can use similar arguments to prove that \(A^k = QD^kQ^{-1}\), justifying our work. But the preceding proof used many properties of matrix multiplication such as the associative law and \(DI = D\). Can we be sure that such laws are valid for matrices with complex entries?

The answer is “Yes!” The reason is that, for the most part, real and complex numbers have the same algebraic properties. Specifically, all the following properties hold for both real and complex numbers:

+   (a) \(a + b = b + a\).
+   (b) \(a + (b + c) = (a + b) + c\).
+   (c) \(a + 0 = a\).
+   (d) For every element \(a\) there is an element \(-a\) such that \(a + (-a) = 0\).
+   (e) \(a(bc) = (ab)c\).
+   (f) \(a1 = 1a = a\).
+   (g) For every element \(a \neq 0\) there is an element \(a^{-1}\) such that \(aa^{-1} = 1\).
+   (h) \(ab = ba\).
+   (i) \(a(b + c) = ab + ac\).

The above properties are referred to as the field properties and any system satisfying these properties is said to be a field. The set of all \(m \times n\) complex matrices (matrices with complex entries) is denoted \(M_{m,n}(n)\). Addition, multiplication by scalars, and matrix multiplication is defined just as in the real case. All of the basic properties of matrix algebra (such as the associative law for matrix multiplication) may be proved directly from the field properties. Hence, they are all true for complex matrices. Thus, our calculation really is correct.

Let us ask a more philosophical question: why were we forced to use the complex numbers to solve a problem that involved only real numbers? The answer is, of course, that the characteristic polynomial for our matrix had complex roots. This demonstrates why the complex numbers were invented in the first place. To find the roots of a second-degree polynomial, one often needs to be able to take the square root