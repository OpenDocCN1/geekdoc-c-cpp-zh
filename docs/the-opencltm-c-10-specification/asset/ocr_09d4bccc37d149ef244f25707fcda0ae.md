and the *Edge Case Behavior in Flush To Zero Mode* sections below (and similar sections for other floating-point precisions) prescribe a result (e.g. ceil( -1 < x < 0 ) returns -0). Those values shall produce exactly the prescribed answers, and no other. Where the \pm symbol is used, the sign shall be preserved. For example, sin(\pm 0) = \pm 0 shall be interpreted to mean sin(+0) is +0 and sin(-0) is -0.

+   - acospi( 1 ) = +0.
+   - acospi( x ) returns a NaN for | x | > 1.
+   - asinpi( \pm 0 ) = \pm 0.
+   - asinpi( x ) returns a NaN for | x | > 1.
+   - atanpi( \pm 0 ) = \pm 0.
+   - atanpi( \pm \infty ) = \pm 0.5.
+   - atan2pi( \pm 0, -0 ) = \pm 1.
+   - atan2pi( \pm 0, +0 ) = \pm 0.
+   - atan2pi( \pm 0, x ) returns \pm 1 for x < 0.
+   - atan2pi( \pm 0, x ) returns \pm 0 for x > 0.
+   - atan2pi( y, \pm 0 ) returns -0.5 for y < 0.
+   - atan2pi( y, \pm 0 ) returns 0.5 for y > 0.
+   - atan2pi( \pm y, -\infty ) returns \pm 1 for finite y > 0.
+   - atan2pi( \pm y, +\infty ) returns \pm 0 for finite y > 0.
+   - atan2pi( \pm \infty, x ) returns \pm 0.5 for finite x.
+   - atan2pi( \pm \infty, -\infty ) returns \pm 0.75.
+   - atan2pi( \pm \infty, +\infty ) returns \pm 0.25.
+   - ceil( -1 < x < 0 ) returns -0.
+   - cospi( \pm 0 ) returns 1
+   - cospi( n + 0.5 ) is + 0 for any integer n where n + 0.5 is representable.
+   - cospi( \pm \infty ) returns a NaN.
+   - exp10( \pm 0 ) returns 1.
+   - exp10( -\infty ) returns +0.
+   - exp10( +\infty ) returns +\infty.
+   - distance( x, y ) calculates the distance from x to y without overflow or extraordinary precision loss due to underflow.
+   - fdim( any, NaN ) returns NaN.
+   - fdim( NaN, any ) returns NaN.
+   - fmod( \pm 0, NaN ) returns NaN.
+   - frexp( +\infty, exp ) returns \pm \infty and stores 0 in exp.
+   - frexp( NaN, exp ) returns the NaN and stores 0 in exp.