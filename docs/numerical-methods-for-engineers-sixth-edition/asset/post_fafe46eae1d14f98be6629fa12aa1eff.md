
![](img/fc7b42e05f5134f23c6670046af93d32_247_0.png)

## PT3.1 MOTIVATION

In Part Two, we determined the value x that satisfied a single equation, f(x) = 0. Now, we deal with the case of determining the values x1, x2, ..., xn that simultaneously satisfy a set of equations

```
f1(x1, x2, ..., xn) = 0
f2(x1, x2, ..., xn) = 0
.
.
.
fn(x1, x2, ..., xn) = 0
```

Such systems can be either linear or nonlinear. In Part Three, we deal with linear algebraic equations that are of the general form

```
a11x1 + a12x2 + ... + a1nxn = b1
a21x1 + a22x2 + ... + a2nxn = b2
.
.
.
an1x1 + an2x2 + ... + annxn = bn
(PT3.1)
```

where the a's are constant coefficients, the b's are constants, and n is the number of equations. All other equations are nonlinear. Nonlinear systems were discussed in Chap. 6 and will be covered briefly again in Chap. 9.

### PT3.1.1 Noncomputer Methods for Solving Systems of Equations

For small numbers of equations (n ≤ 3), linear (and sometimes nonlinear) equations can be solved readily by simple techniques. Some of these methods will be reviewed at the beginning of Chap. 9. However, for four or more equations, solutions become arduous and computers must be utilized. Historically, the inability to solve all but the smallest sets of equations by hand has limited the scope of problems addressed in many engineering applications.

Before computers, techniques to solve linear algebraic equations were time-consuming and awkward. These approaches placed a constraint on creativity because the methods were often difficult to implement and understand. Consequently, the techniques were sometimes overemphasized at the expense of other aspects of the problem-solving process such as formulation and interpretation (recall Fig. PT1.1 and accompanying discussion).

The advent of easily accessible computers makes it possible and practical for you to solve large sets of simultaneous linear algebraic equations. Thus, you can approach more complex and realistic examples and problems. Furthermore, you will have more time to test your creative skills because you will be able to place more emphasis on problem formulation and solution interpretation.

### PT3.1.2 Linear Algebraic Equations and Engineering Practice

Many of the fundamental quantities of engineering are based on conservation laws (recall Table 1.1). Some familiar quantities that conform to such laws are mass, energy, and momentum. In mathematical terms, these principles lead to balance or continuity equations that relate system behavior as represented by the levels or response of the quantity being modeled to the properties or characteristics of the system and the external stimuli or forcing functions acting on the system.

As an example, the principle of mass conservation can be used to formulate a model for a series of chemical reactors (Fig. PT3.1a). For this case, the quantity being modeled is the mass of the chemical in each reactor. The system properties are the reaction characteristics of the chemical and the reactors’ sizes and flow rates. The forcing functions are the feed rates of the chemical into the system.

In Part Two, you saw how single-component systems result in a single equation that can be solved using root-location techniques. Multicomponent systems result in a coupled set of mathematical equations that must be solved simultaneously. The equations are coupled

FIGURE PT3.1

Two types of systems that can be modeled using linear algebraic equations: (a) lumped variable system that involves coupled finite components and (b) distributed variable system that involves a continuum.

![](img/fc7b42e05f5134f23c6670046af93d32_249_0.png)

because the individual parts of the system are influenced by other parts. For example, in Fig. PT3.1a, reactor 4 receives chemical inputs from reactors 2 and 3. Consequently, its response is dependent on the quantity of chemical in these other reactors.

When these dependencies are expressed mathematically, the resulting equations are often of the linear algebraic form of Eq. (PT3.1). The x's are usually measures of the magnitudes of the responses of the individual components. Using Fig. PT3.1a as an example, x1 might quantify the amount of mass in the first reactor, x2 might quantify the amount in the second, and so forth. The a's typically represent the properties and characteristics that bear on the interactions between components. For instance, the a's for Fig. PT3.1a might be reflective of the flow rates of mass between the reactors. Finally, the b's usually represent the forcing functions acting on the system, such as the feed rate in the Fig. PT3.1a. The applications in Chap. 12 provide other examples of such equations derived from engineering practice.

Multicomponent problems of the above type arise from both lumped (macro-) or distributed (micro-) variable mathematical models (Fig. PT3.1). Lumped variable problems involve coupled finite components. Examples include trusses (Sec. 12.2), reactors (Fig. PT3.1a and Sec. 12.1), and electric circuits (Sec. 12.3). These types of problems use models that provide little or no spatial detail.

Conversely, distributed variable problems attempt to describe spatial detail of systems on a continuous or semicontinuous basis. The distribution of chemicals along the length of an elongated, rectangular reactor (Fig. PT3.1b) is an example of a continuous variable model. Differential equations derived from the conservation laws specify the distribution of the dependent variable for such systems. These differential equations can be solved numerically by converting them to an equivalent system of simultaneous algebraic equations. The solution of such sets of equations represents a major engineering application area for the methods in the following chapters. These equations are coupled because the variables at one location are dependent on the variables in adjoining regions. For example, the concentration at the middle of the reactor is a function of the concentration in adjoining regions. Similar examples could be developed for the spatial distribution of temperature or momentum. We will address such problems when we discuss differential equations later in the book.

Aside from physical systems, simultaneous linear algebraic equations also arise in a variety of mathematical problem contexts. These result when mathematical functions are required to satisfy several conditions simultaneously. Each condition results in an equation that contains known coefficients and unknown variables. The techniques discussed in this part can be used to solve for the unknowns when the equations are linear and algebraic. Some widely used numerical techniques that employ simultaneous equations are regression analysis (Chap. 17) and spline interpolation (Chap. 18).

## PT3.2 MATHEMATICAL BACKGROUND

All parts of this book require some mathematical background. For Part Three, matrix notation and algebra are useful because they provide a concise way to represent and manipulate linear algebraic equations. If you are already familiar with matrices, feel free to skip to Sec. PT3.3. For those who are unfamiliar or require a review, the following material provides a brief introduction to the subject.

![](img/fc7b42e05f5134f23c6670046af93d32_251_0.png)

FIGURE PT3.2 A matrix.

### PT3.2.1 Matrix Notation

A matrix consists of a rectangular array of elements represented by a single symbol. As depicted in Fig. PT3.2, [A] is the shorthand notation for the matrix and $a_{ij}$ designates an individual element of the matrix.

A horizontal set of elements is called a row and a vertical set is called a column. The first subscript $i$ always designates the number of the row in which the element lies. The second subscript $j$ designates the column. For example, element $a_{23}$ is in row 2 and column 3. The matrix in Fig. PT3.2 has $n$ rows and $m$ columns and is said to have a dimension of $n$ by $m$ (or $n \times m$). It is referred to as an $n$ by $m$ matrix. Matrices with row dimension $n = 1$, such as

```
[B] = [b_1 b_2 ... b_n]
```

are called row vectors. Note that for simplicity, the first subscript of each element is dropped. Also, it should be mentioned that there are times when it is desirable to employ a special shorthand notation to distinguish a row matrix from other types of matrices. One way to accomplish this is to employ special open-topped brackets, as in [B].

Matrices with column dimension $m = 1$, such as

```
[C] = [c_1 c_2 ... c_n]
```

are referred to as column vectors. For simplicity, the second subscript is dropped. As with the row vector, there are occasions when it is desirable to employ a special shorthand notation to distinguish a column matrix from other types of matrices. One way to accomplish this is to employ special brackets, as in [C].
