```
```cpp
// narrows
complex<double> z2 = 1.3333333333333333;// narrows
z1=z2; // narrows
```
```

To protect against accidental narrowing, use {} initialization:

```
```cpp
complex<float> z3 {1.3333333333333333};
// error : narrowing conversion
```
```

In addition to the members of **complex**, **<complex>** offers a host of useful operations: **complex Operators**

+   - **z1+z2**
+     Addition
+   - **z1-z2**
+     Subtraction
+   - **z1*z2**
+     Multiplication
+   - **z1/z2**
+     Division
+   - **z1==z2**
+     Equality
+   - **z1!=z2**
+     Inequality