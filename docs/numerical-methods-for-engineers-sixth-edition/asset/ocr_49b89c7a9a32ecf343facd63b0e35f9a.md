# Box 10.1 Interpreting the Elements of the Matrix Inverse as a Measure of Ill-Conditioning

One method for assessing a system’s condition is to scale [A] so that the largest element in each row is 1 and then compute [A]⁻¹. If elements of [A]⁻¹ are several orders of magnitude greater than the elements of the original scaled matrix, it is likely that the system is ill-conditioned.

Insight into this approach can be gained by recalling that a way to check whether an approximate solution {X} is acceptable is to substitute it into the original equations and see whether the original right-hand-side constants result. This is equivalent to

{R} = {B} − [A]{X}  (B10.1.1)

where {R} is the residual between the right-hand-side constants and the values computed with the solution {X}. If {R} is small, we might conclude that the {X} values are adequate. However, suppose that {X} is the exact solution that yields a zero residual, as in

{0} = {B} − [A]{X}  (B10.1.2)

Subtracting Eq. (B10.1.2) from (B10.1.1) yields

{R} = [A]{{X} − {X̃}}

Multiplying both sides of this equation by [A]⁻¹ gives

{X} − {X̃} = [A]⁻¹{R}

This result indicates why checking a solution by substitution can be misleading. For cases where elements of [A]⁻¹ are large, a small discrepancy in the right-hand-side residual {R} could correspond to a large error {X} − {X̃} in the calculated value of the unknowns. In other words, a small residual does not guarantee an accurate solution. However, we can conclude that if the largest element of [A]⁻¹ is on the order of magnitude of unity, the system can be considered to be well-conditioned. Conversely, if [A]⁻¹ includes elements much larger than unity, we conclude that the system is ill-conditioned.

+   2. Multiply the inverse by the original coefficient matrix and assess whether the result is close to the identity matrix. If not, it indicates ill-conditioning.

+   3. Invert the inverted matrix and assess whether the result is sufficiently close to the original coefficient matrix. If not, it again indicates that the system is ill-conditioned.

Although these methods can indicate ill-conditioning, it would be preferable to obtain a single number (such as the condition number from Sec. 4.2.3) that could serve as an indicator of the problem. Attempts to formulate such a matrix condition number are based on the mathematical concept of the norm.

# 10.3.1 Vector and Matrix Norms

A norm is a real-valued function that provides a measure of the size or “length” of multi-component mathematical entities such as vectors and matrices (see Box 10.2).

A simple example is a vector in three-dimensional Euclidean space (Fig. 10.6) that can be represented as

[F] = [a  b  c]

where a, b, and c are the distances along the x, y, and z axes, respectively. The length of this vector—that is, the distance from the coordinate (0, 0, 0) to (a, b, c)—can be simply computed as

||F||e = √(a² + b² + c²)

where the nomenclature ||F||e indicates that this length is referred to as the Euclidean norm of [F].