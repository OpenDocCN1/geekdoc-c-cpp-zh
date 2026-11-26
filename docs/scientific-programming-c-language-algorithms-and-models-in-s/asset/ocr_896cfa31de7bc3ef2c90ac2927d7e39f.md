# Numerical interpolation and integration

> If in any figure [...] any number of parallelograms [...] are inscribed [...] then the width of these parallelograms is diminished and their number increased indefinitely, I say that the ultimate ratios which the inscribed figure [...], the circumscribed figure [...], and the curvilinear figure [...], have to one another are ratios of equality
> 
> Isaac Newton, *Principia Mathematica* (1725).

In this chapter we discuss how to translate nontrivial mathematical operations in algorithms and thus, in C programs. It is therefore of a more mathematical nature compared to the previous ones: it is dedicated to the basic techniques of numerical analysis to interpolate and integrate functions. There are many ways to numerically interpolate or integrate a function. Each one of these is either more appropriate to treat a certain class of functions or optimized with respect to certain characteristics (speed, precision, etc.). In the following we only consider the basic techniques.

# 8.1 Interpolation

The value of many mathematical function is known with infinite precision only in a finite number of points. For example, the values of the trigonometric functions are only known exactly for certain particular angles. To evaluate these type of functions in a point intermediate to these ones where the function is known exactly, we can *interpolate* the values: we can esti