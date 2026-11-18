# ALGORITHM 1: FRACTIONAL DIVISION

+   INPUT dividend \( r_d \), divisor \( r_s \); sign of dividend \( s_x \), sign of divisor \( s_y \); integer \( 2^N \).
+   OUTPUT quotient \( \alpha_z \), integer \( \beta_z \), sign \( s_z \).
+   1. Set \( \alpha_z=0 \), and \( s_z=1 \).
+   2. If \( s_x \neq s_y \) then Set \( s_z=-1 \).
+   3. While \( |r_s| \ge |r_d| \) do Step 4.
+   4. Set \( \alpha_z=\alpha_z+1 \), and \( |r_s|=|r_s|-|r_d| \).
+   5. Set \( dr_x=|r_s| \).
+   6. Set \( \beta_{min,x}=0, \beta_{max,x}=|r_s|, \beta_{min,z}=0 \), and \( \beta_{max,z}=2^N \).
+   7. While \( \beta_{max,x}-\beta_{min,x} \ge 1 \) do Steps 8-9.
+   8. Compute \( \beta_{mid,x}=(\beta_{min,x}+\beta_{max,x})/2 \), and \( \beta_{mid,z}=(\beta_{min,z}+\beta_{max,z})/2 \).
+   9. If \( dr_x < \beta_{mid,x} \) then
+      Set \( \beta_{min,y}=\beta_{mid,y} \) and \( \beta_{max,x}=\beta_{mid,x} \).
+      Else
+      Set \( \beta_{min,y}=\beta_{mid,y} \) and \( \beta_{min,x}=\beta_{mid,x} \).
+   10. If \( dr_x < \beta_{min,y} > \beta_{max,y} - dr_x \) then
+       Set \( \beta_z=\beta_{min,z} \).
+       Else
+       Set \( \beta_z=\beta_{max,z} \).
+   11. OUTPUT(\( \alpha_z, \beta_z, s_z \)).
+   STOP.

where \( z, a, b \) are integers, and \( a, z > 0 \). In our investigation, the square root of a real number \( r \) can be defined as follows:

\(\sqrt{r} = \sqrt{\alpha + \frac{\beta}{2^N}} = \sqrt{c^2 + (d + \frac{\beta}{2^N})}.\) (9)

In (9), the five variables (i.e., \( a, \beta, c, d, \) and \( N \)) are integers, where \( \alpha=c^2+d \) and \( a > 0 \). Put (9) into (8), the square root is approximately formulated as,

\(\sqrt{r} \approx c + 2T_1 - T T_3,\) (10)
where \( T_1 = \text{fDIV} \begin{pmatrix} \frac{d + \frac{\beta}{2^N}}{4c} \end{pmatrix} \), and \( T_3 = \text{fDIV} \begin{pmatrix} \frac{d + \frac{\beta}{2^N}}{2c^2 + d + \frac{\beta}{2^N}} \end{pmatrix} \).

In the above equation, fDIV represents the fractional division. \( T_1 \) and \( T_3 \) are computed using the proposed fractional mentioned in Section 2.3. When \( \alpha \) is equal to zero, the equation (10) is modified as follows: