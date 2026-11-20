```
```
Math.pow(4.5, 0); // Any number to the power of 0 is 1
<< 1

Math.pow(27, 1/3); // A nice way to do cube roots
<< 3
```
```

The Math.sqrt() method returns the positive square root of a number:

```
```
Math.sqrt(121);
<< 11

Math.sqrt(2); // same as Math.SQRT2
<< 1.4142135623730951

Math.sqrt(-1); // imaginary numbers aren't supported!
<< NaN
```
```

The Math.cbrt() method was introduced in ES6, which returns the cube root of numbers:

```
```
Math.cbrt(8);
<< 2

Math.cbrt(-1000);
<< -10
```
```

The Math.hypot() method was also introduced in ES6. It returns the square root of the sum of the squares of all its arguments. This can be used to calculate the hypotenuse of a right-angled triangle:

```
```
Math.hypot(3,4); // returns the square root of 3 squared + 4
↳ squared
<< 5
```
```