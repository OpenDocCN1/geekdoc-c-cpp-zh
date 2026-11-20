![](bbox=[0.326, 0.176, 0.655, 0.423])

+   given three points \(a = (a_x, a_y)\), \(b = (b_x, b_y)\), and \(c = (c_x, c_y)\) in \(\mathbb{R}^2\), determine to which side of directed line through \(a\) and \(b\) point \(c\) lies

+   can be determined from sign of determinant of \(2 \times 2\) matrix

+   orient2d(a, b, c) = det \(\begin{bmatrix} a_x - c_x & b_x - c_x \\ a_y - c_y & b_y - c_y \end{bmatrix}\)

+   if orient2d(a, b, c) is positive, negative, or zero, then \(c\) is to left of, to right of, or collinear with directed line (through \(a\) and \(b\)), respectively