# math Module

+   - **e**
+     This constant is the value of e, the base of the natural logarithms.
+   - **pi**
+     This constant is the value of π.
+   - **acos(x)**
+     This function returns the angle with the given cosine, cos⁻¹ x ∈ [0, π].
+     Parameter: x A floating-point value between -1 and 1
+     Returns: The arc cosine of the argument, in radians
+   - **asin(x)**
+     This function returns the angle with the given sine, sin⁻¹ x ∈ [-π/2, π/2].
+     Parameter: x A floating-point value between -1 and 1
+     Returns: The arc sine of the argument, in radians
+   - **atan(x)**
+     This function returns the angle with the given tangent, tan⁻¹ x ∈ (-π/2, π/2).
+     Parameter: x A floating-point value
+     Returns: The arc tangent of the argument, in radians
+   - **atan2(y, x)**
+     This function returns the angle with the given tangent, tan⁻¹(y/x) ∈ (-π, π]. If x equal zero, or if it is necessary to distinguish "northwest" from "southeast" and "northeast" from "southwest", use this function instead of atan(y/x).
+     Parameters: y, x Two floating-point values
+     Returns: The angle, in radians, between the points (0, 0) and (x, y)
+   - **ceil(x)**
+     This function returns the smallest integer ≥ x (as a floating-point value).
+     Parameter: x A floating-point value
+     Returns: The smallest integer greater than or equal to the argument
+   - **cos(x)**
+     This function returns the cosine of an angle given in radians.
+     Parameter: x An angle in radians
+     Returns: The cosine of the argument
+   - **degrees(x)**
+     This function converts radians to degrees.
+     Parameter: x An angle in radians
+     Returns: The angle in degrees
+   - **exp(x)**
+     This function returns the value eˣ, where e is the base of the natural logarithms.
+     Parameter: x A floating-point value
+     Returns: eˣ