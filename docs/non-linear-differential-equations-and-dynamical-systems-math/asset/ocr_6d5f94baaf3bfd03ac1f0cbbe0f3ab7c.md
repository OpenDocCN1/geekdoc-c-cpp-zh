illustrated next by \( N - 2 = 2 \) steps for an integrable first-order differential in \( N = 4 \) variables. Consider the first-order differential in four variables:

\( (2x_1 + x_2^2 + 2x_1x_4 - x_3) dx_1 + 2x_1x_2 dx_2 - x_1 dx_3 + x_1^2 dx_4 = 0, \) (3.319)

whose vector of coefficients is:

\( \{X_1, X_2, X_3, X_4\} = \{2x_1 + x_2^2 + 2x_1x_4 - x_3, 2x_1x_2, -x_1, x_1^2\}; \) (3.320)

the curl bivector (3.278c) of the vector of coefficients (3.320) is zero, and thus (3.319) is an exact first-order differential in four variables. Taking \( x_1, x_2 \) as parameters (3.321a, b), the first-order differential (3.319) reduces (3.321c) to two variables \( x_3, x_4 \):

\( x_1, x_2 = const: \quad 0 = -x_1 dx_3 + x_1^2 dx_4 = du, \quad u \equiv -x_1 x_3 + x_1^2 x_4, \) (3.321a-d)

and has integral (3.321d). Next consider \( x_1 \) to be a variable, leaving \( x_2 \) constant (3.322a) and leading to (3.322b):

\( x_2 = const: \quad du = -x_1 dx_3 + x_1^2 dx_4 + (2x_1x_4 - x_3) dx_1, \) (3.322a, b)

where the first two terms coincide with two terms of the first-order differential (3.319) in three variables \( x_1, x_3, x_4 \):

\( x_2 = const: \quad 0 = (2x_1 + x_2^2 + 2x_1x_4 - x_3) dx_1 - x_1 dx_3 + x_1^2 dx_4, \) (3.323a, b)

substitution of (3.322b) in (3.323b) leads to (3.324a), whose primitive is (3.324b):

\( 0 = (2x_1 + x_2^2) dx_1 + du = dv, \quad v \equiv u + x_1^2 + x_1 x_2^2. \) (3.324a, b)

Taking all \( x_1, x_2, x_3, x_4 \) in (3.324b) as variables leads to (3.325a):

\( dv = d(u + x_1^2 + x_1 x_2^2) = du + (2x_1 + x_2^2) dx_1 + 2x_1 x_2 dx_2 = 0, \) (3.325a, b)

that coincides with (3.319) by (3.322b), implying (3.325b). From (3.324b) and (3.321d) follows (3.326):

\( C = v = u + x_1^2 + x_1 x_2^2 = x_1^2 + x_1 x_2^2 - x_1 x_3 + x_1^2 x_4, \) (3.326)

that is the solution (3.326) of the first-order differential (3.319). It can be checked that differentiation of (3.326) leads back to (3.319). The main results on first-order differentials are summarized next for two/three/more variables (notes 3.13/3.14/3.15).