# 3.4.1 TRIGONOMETRIC FUNCTIONS

Excel provides a complete family of *trigonometric and inverse trigonometric functions*. These are summarized in Table 3.2 and relate to the diagrams in Figure 3.30.

The ATAN function returns an angle in quadrants I and IV. For the second example in the figure, it will not return the correct angle, \(\theta'\). The ATAN2 function is called a *four-quadrant arctangent* because it will return angle \(\theta'\) correctly in all quadrants.

The angles, \(\theta\) and \(\theta'\), represented in Table 3.2 and Figure 3.28 are in radians. These can be converted to degrees and back using the relationships based on the fact that \(180^\circ = \pi\) radians,

degrees = radians \(\times\) (180/\(\pi\)) and radians = degrees \(\times\) (\(\pi\)/180)

Alternately, Excel provides functions DEGREES(*) and RADIANS(*) that carry out these conversions.

| Sine | SIN(\(\theta\)) | y/h | Cosecant | CSC(\(\theta\)) | h/y | 1/SIN(\(\theta\)) |
|---|---|---|---|---|---|---|
| Cosine | COS(\(\theta\)) | x/h | Secant | SEC(\(\theta\)) | h/x | 1/COS(\(\theta\)) |
| Tangent | TAN(\(\theta\)) | y/x | Cotangent | COT(\(\theta\)) | x/y | 1/TAN(\(\theta\)) |
| Arcsin | ASIN(y/h) | \(\theta\) | | | | |
| Arccos | ACOS(x/h) | \(\theta\) | | | | |
| Arctan | ATAN(y/x) | \(\theta\) | | | | |
| Arctan | ATAN2(x', y') | \(\theta'\) | | | | |

![](bbox=[0.22, 0.7, 0.78, 0.89])

FIGURE 3.30 Trigonometric relationships in quadrants I and III.