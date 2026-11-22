# Roots of Polynomials

In this chapter, we will discuss methods to find the roots of polynomial equations of the general form

$f_n(x) = a_0 + a_1x + a_2x^2 + \cdots + a_nx^n$ (7.1)

where \(n\) = the order of the polynomial and the \(a\)’s = constant coefficients. Although the coefficients can be complex numbers, we will limit our discussion to cases where they are real. For such cases, the roots can be real and/or complex.

The roots of such polynomials follow these rules:

+   1. For an \(n\)th-order equation, there are \(n\) real or complex roots. It should be noted that these roots will not necessarily be distinct.
+   2. If \(n\) is odd, there is at least one real root.
+   3. If complex roots exist, they exist in conjugate pairs (that is, \(\lambda + \mu i\) and \(\lambda - \mu i\)), where \(i = \sqrt{-1}\).

Before describing the techniques for locating the roots of polynomials, we will provide some background. The first section offers some motivation for studying the techniques; the second deals with some fundamental computer manipulations involving polynomials.

# 7.1 POLYNOMIALS IN ENGINEERING AND SCIENCE

Polynomials have many applications in engineering and science. For example, they are used extensively in curve-fitting. However, we believe that one of their most interesting and powerful applications is in characterizing dynamic systems and, in particular, linear systems. Examples include mechanical devices, structures, and electrical circuits. We will be exploring specific examples throughout the remainder of this text. In particular, they will be the focus of several of the engineering applications throughout the remainder of this text.

For the time being, we will keep the discussion simple and general by focusing on a simple second-order system defined by the following linear ordinary differential equation (or ODE):

\(a_2 \frac{d^2y}{dt^2} + a_1 \frac{dy}{dt} + a_0y = F(t)\) (7.2)