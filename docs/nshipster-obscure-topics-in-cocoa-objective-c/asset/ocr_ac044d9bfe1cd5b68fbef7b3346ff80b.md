# NSExpression

# Evaluating Math

```
NSExpression *expression = [NSExpression expressionWithFormat:@"4 + 5 - 2**3"];
id value = [expression expressionValueWithObject:nil
// 1
```

# Functions

+   1. Statistics
+      o average:
+      o sum:
+      o count:
+      o min:
+      o max:
+      o median:
+      o mode:
+      o stddev:
+   2. Basic Arithmetic
+      o addTo:
+      o from:subtract:
+      o multiplyBy:
+      o divideBy:
+      o modulusBy:
+      o abs:
+   3. Advanced Arithmetic
+      o sqrt:
+      o log:
+      o ln:
+      o raiseToPower:
+      o exp:
+   4. Bounding Functions
+      o ceiling: - the smallest integral value not less than the value in the array
+      o trunc: - the integral value nearest to but no greater than the value in the array
+   5. Functions Shadowing math.h Functions
+      o floor:
+   6. Random Functions
+      o random
+      o random:
+   7. Binary Arithmetic
+      o bitwiseAnd:with: