# 10.1 AUTOMATING ENGINEERING FORMULAS AS USER-DEFINED FUNCTIONS

Engineering formulas can get lengthy and having to recreate them for use in different cells, worksheets, or even other workbooks can be tedious and raise the likelihood of making errors. Take for example a formula we have encountered earlier in the text for computing the volume of liquid in a partially filled, horizontal, cylindrical tank, as illustrated in Figure 10.1.

$V = \left( R^2 \cos \left( \frac{R-h}{R} \right) - (R-h)\sqrt{2Rh-h^2} \right) L$ (10.1)

+   where:
+   * R: inside radius of tank
+   * h: depth of liquid at tank centerline
+   * L: length of tank
+   * V: volume of liquid

If we enter this formula in a spreadsheet cell, using named cells for R, h, and L, it would look like

```
=(R_^2*COS((R_-h)/R_)-(R_-h)*SQRT(2*R_*h-h^2))*L
```

This is a good case for simplifying this with a user-defined function,

```
=CylTankVol(R_,h_,L)
```

You will note that we have used a cell name R_, since, as you know, R is not allowed.

The user-defined function can be created by opening the Visual Basic Editor, inserting a new module in the current project, and entering the code

```
Function CylTankVol(R_, h_, L)
CylTankVol = (R ^ 2 * Cos((R - h) / R) _ - (R - h) * Sqr(2 * R * h _
- (R - h) * Sqr(2 * R ^ 2 * r - h ^ 2)) * L
End Function
```

![](bbox=[0.23, 0.76, 0.77, 0.89])

FIGURE 10.1 Horizontal cylindrical tank partially filled with liquid.