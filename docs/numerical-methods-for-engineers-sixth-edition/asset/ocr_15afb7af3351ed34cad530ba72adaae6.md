where velocity $v =$ the dependent variable, time $t =$ the independent variable, the gravitational constant $g =$ the forcing function, and the drag coefficient $c$ and mass $m =$ parameters. If the parameters are known, Eq. (PT2.3) can be used to predict the parachutist's velocity as a function of time. Such computations can be performed directly because $v$ is expressed *explicitly* as a function of time. That is, it is isolated on one side of the equal sign.

However, suppose we had to determine the drag coefficient for a parachutist of a given mass to attain a prescribed velocity in a set time period. Although Eq. (PT2.3) provides a mathematical representation of the interrelationship among the model variables and parameters, it cannot be solved explicitly for the drag coefficient. Try it. There is no way to rearrange the equation so that $c$ is isolated on one side of the equal sign. In such cases, $c$ is said to be *implicit*.

This represents a real dilemma, because many engineering design problems involve specifying the properties or composition of a system (as represented by its parameters) to ensure that it performs in a desired manner (as represented by its variables). Thus, these problems often require the determination of implicit parameters.

The solution to the dilemma is provided by numerical methods for roots of equations. To solve the problem using numerical methods, it is conventional to reexpress Eq. (PT2.3). This is done by subtracting the dependent variable $v$ from both sides of the equation to give

```
f(c) = \frac{gm}{c} \left( 1 - e^{-(c/m)t} \right) - v
```

The value of $c$ that makes $f(c) = 0$ is, therefore, the root of the equation. This value also represents the drag coefficient that solves the design problem.

Part Two of this book deals with a variety of numerical and graphical methods for determining roots of relationships such as Eq. (PT2.4). These techniques can be applied to engineering design problems that are based on the fundamental principles outlined in Table PT2.1 as well as to many other problems confronted routinely in engineering practice.

# PT2.2 MATHEMATICAL BACKGROUND

For most of the subject areas in this book, there is usually some prerequisite mathematical background needed to successfully master the topic. For example, the concepts of error estimation and the Taylor series expansion discussed in Chaps. 3 and 4 have direct relevance to our discussion of roots of equations. Additionally, prior to this point we have mentioned the terms "algebraic" and "transcendental" equations. It might be helpful to formally define these terms and discuss how they relate to the scope of this part of the book.

By definition, a function given by $y = f(x)$ is algebraic if it can be expressed in the form

```
f_n y^n + f_{n-1} y^{n-1} + \cdots + f_1 y + f_0 = 0
```

where $f_i =$ an ith-order polynomial in $x$. *Polynomials* are a simple class of algebraic functions that are represented generally by

```
f_n(x) = a_0 + a_1 x + a_2 x^2 + \cdots + a_n x^n
```