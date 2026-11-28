needed initial investment. The program should make use of the math library for the value of e (use the macro defined as M\_E) and the pow() function to calculate the power.

+   6. The following formula can be used to describe the dimensions of a loading ramp:

```
\(\sin(\theta) = \frac{h}{l}\)
```

where \(\theta\) is the incline angle of the ramp, \(h\) is the height of the ramp, and \(l\) is the length of the ramp. Write a program that calculates the needed length of a ramp given a desired incline and height. For example, given an incline of 9.5 degrees and a height of 0.5 m, a ramp needs to be 3.03 m in length. The program should prompt the user for the needed values and calculate and report the required length. The program should make use of the math library for the sin() function, and should use the macro M\_PI for the value of \(\pi\) to convert degrees to radians (radians = degrees x \(\frac{\pi}{180}\)).

+   7. Write a program that makes use of the math library to solve triangles. A triangle has six values of interest, which are the lengths for each of its sides, and the angles of each corner:

![](bbox=[0.4, 0.485, 0.75, 0.635])

The Law of Cosines states that

```
\(A^2 = B^2 + C^2 - 2BC \cos a\)
\(B^2 = A^2 + C^2 - 2AC \cos b\)
\(C^2 = A^2 + B^2 - 2AB \cos c\)
(8.1)
```

The Law of Sines states that

```
\(\frac{A}{\sin a} = \frac{B}{\sin b} = \frac{C}{\sin c}\)
```

Given any three of the six unknown values, it is possible to solve for the remaining three values using these equations. That is the goal of the program. The program