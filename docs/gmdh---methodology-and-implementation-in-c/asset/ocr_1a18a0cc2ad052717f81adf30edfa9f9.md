# Introduction

Godfrey C. Onwubolu

The group method of data handling (GMDH) [1] is a family of algorithms for computer-based mathematical modeling and structural identification. Most GMDH algorithms are characterized by an inductive self-organizing procedure used for obtaining a multiparametric model. Specific behavior characteristics of GMDH enabled its successful use in fields such as data mining, knowledge discovery, forecasting, complex systems modeling, optimization and pattern recognition.

It is supposed that an object investigated with GMDH is represented by multiple inputs and at least one output. It is also supposed that the object can be modeled by a certain subset of components of the base function (1.1):

$Y(x_1, ..., x_n) = a_0 + \sum_{i=1}^k a_i f_i$ \n (1.1)

where: $x$ = inputs, $Y$ = output, $a$ = coefficients, $f$ = elementary functions dependent on different sets of inputs and $k$ = number of base function components.

GMDH algorithm has to consider some *partial models* — component subsets of the base function (1.1) and choose an optimal model structure that is indicated by the minimum value of an *external criterion*. The main advantage derived from such a procedure is that the identified model has an optimal complexity adequate to the level of noise in the input data (noise-resistant modeling).

The relationship between the inputs and the output of a multiple inputs single output self-organizing network can be represented by an infinite