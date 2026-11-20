+   in case of floating-point interval arithmetic, interval bounds are floating-point values

+   that is, represent intervals of following form, where F is set of machine-representable real numbers:
+   
+   \([a_1, a_2] = \{x \in F \mid a_1 \le x \le a_2\}\)

+   since floating-point value can only represent finite number of real numbers, some real numbers cannot be represented exactly

+   when arithmetic operation performed, result must always be rounded to machine-representable value

+   processor typically allows for control over how rounding performed by supporting several rounding modes, such as:
+   - round to nearest
+   - round towards zero
+   - round upwards (i.e., towards \(+\infty\))
+   - round downwards (i.e., towards \(-\infty\))