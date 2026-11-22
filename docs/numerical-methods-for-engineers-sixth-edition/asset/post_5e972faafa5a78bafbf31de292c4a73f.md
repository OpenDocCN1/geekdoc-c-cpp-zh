
a difficult program to one that is user-friendly. Ways to do this were introduced in Chap. 2 and are elaborated throughout the book.

- 7. Maintenance. Programs for solving engineering problems require maintenance because during application, difficulties invariably occur. Maintenance may require changing the program code or expanding the documentation. Simple programs and numerical algorithms are simpler to maintain.

The chapters that follow involve the development of various types of numerical methods for various types of mathematical problems. Several alternative methods will be given in each chapter. These various methods (rather than a single method chosen by the authors) are presented because there is no single “best” method. There is no best method because there are many trade-offs that must be considered when applying the methods to practical problems. A table that highlights the trade-offs involved in each method will be found at the end of each part of the book. This table should assist you in selecting the appropriate numerical procedure for your particular problem context.

## PT1.5 IMPORTANT RELATIONSHIPS AND FORMULAS

Table PT1.2 summarizes important information that was presented in Part One. The table can be consulted to quickly access important relationships and formulas. The epilogue of each part of the book will contain such a summary.

## PT1.6 ADVANCED METHODS AND ADDITIONAL REFERENCES

The epilogue of each part of the book will also include a section designed to facilitate and encourage further studies of numerical methods. This section will reference other books on the subject as well as material related to more advanced methods.¹

To extend the background provided in Part One, numerous manuals on computer programming are available. It would be difficult to reference all the excellent books and manuals pertaining to specific languages and computers. In addition, you probably already have material from your previous exposure to programming. However, if this is your first experience with computers, your instructor and fellow students should also be able to advise you regarding good reference books for the machines and languages available at your school.

As for error analysis, any good introductory calculus book will include supplementary material related to subjects such as the Taylor series expansion. Texts by Swokowski (1979), Thomas and Finney (1979), and Simmons (1985) provide very readable discussions of these subjects. In addition, Taylor (1982) presents a nice introduction to error analysis.

Finally, although we hope that our book serves you well, it is always good to consult other sources when trying to master a new subject. Burden and Faires (2005); Ralston and Rabinowitz (1978); Hoffman (1992); and Carnahan, Luther, and Wilkes (1969) provide

¹Books are referenced only by author here; a complete bibliography will be found at the back of this text.

| | |
|---|---|
| **TABLE PT1.2 Summary of important information presented in Part One.** | |
| **Error Definitions** | |
| True error | $E_t = \text{true value} - \text{approximation}$ |
| True percent relative error | $\epsilon_t = \frac{\text{true value} - \text{approximation}}{\text{true value}} 100\%$ |
| Approximate percent relative error | $\epsilon_a = \frac{\text{present approximation} - \text{previous approximation}}{\text{present approximation}} 100\%$ |
| Stopping criterion | Terminate computation when $|\epsilon_a| < \epsilon_s$ where $\epsilon_s$ is the desired percent relative error |
| **Taylor Series** | |
| Taylor series expansion | $f(x_{i+1}) = f(x_i) + f'(x_i)h + \frac{f''(x_i)}{2!}h^2 + \frac{f'''(x_i)}{3!}h^3 + \cdots + \frac{f^{(n)}(x_i)}{n!}h^n + R_n$ |
| where | |
| Remainder | $R_n = \frac{f^{(n+1)}(\xi)}{(n+1)!}h^{n+1}$ or $R_n = O(h^{n+1})$ |
| **Numerical Differentiation** | |
| First forward finite divided difference | $f'(x_i) = \frac{f(x_{i+1}) - f(x_i)}{h} + O(h)$ |
| | (Other divided differences are summarized in Chaps. 4 and 23.) |
| **Error Propagation** | |
| For n independent variables $x_1, x_2, \dots, x_n$ having errors $\Delta x_1, \Delta x_2, \dots, \Delta x_n$, the error in the function $f$ can be estimated via | $\Delta f = \left| \frac{\partial f}{\partial x_1} \right| \Delta x_1 + \left| \frac{\partial f}{\partial x_2} \right| \Delta x_2 + \cdots + \left| \frac{\partial f}{\partial x_n} \right| \Delta x_n$ |

comprehensive discussions of most numerical methods. Other enjoyable books on the subject are Gerald and Wheatley (2004), and Cheney and Kincaid (2008). In addition, Press et al. (2007) include algorithms to implement a variety of methods, and Moler (2004) and Chapra (2007) are devoted to numerical methods with MATLAB.

![](img/fc7b42e05f5134f23c6670046af93d32_133_0.png)

## PT2.1 MOTIVATION

Years ago, you learned to use the quadratic formula

```
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} (PT2.1)
```

to solve

```
f(x) = ax^2 + bx + c = 0 (PT2.2)
```

The values calculated with Eq. (PT2.1) are called the “roots” of Eq. (PT2.2). They represent the values of x that make Eq. (PT2.2) equal to zero. Thus, we can define the root of an equation as the value of x that makes f(x) = 0. For this reason, roots are sometimes called the zeros of the equation.

Although the quadratic formula is handy for solving Eq. (PT2.2), there are many other functions for which the root cannot be determined so easily. For these cases, the numerical methods described in Chaps. 5, 6, and 7 provide efficient means to obtain the answer.

### PT2.1.1 Noncomputer Methods for Determining Roots

Before the advent of digital computers, there were several ways to solve for roots of algebraic and transcendental equations. For some cases, the roots could be obtained by direct methods, as was done with Eq. (PT2.1). Although there were equations like this that could be solved directly, there were many more that could not. For example, even an apparently simple function such as f(x) = e^-x - x cannot be solved analytically. In such instances, the only alternative is an approximate solution technique.

One method to obtain an approximate solution is to plot the function and determine where it crosses the x axis. This point, which represents the x value for which f(x) = 0, is the root. Graphical techniques are discussed at the beginning of Chaps. 5 and 6.

Although graphical methods are useful for obtaining rough estimates of roots, they are limited because of their lack of precision. An alternative approach is to use trial and error. This “technique” consists of guessing a value of x and evaluating whether f(x) is zero. If not (as is almost always the case), another guess is made, and f(x) is again evaluated to determine whether the new value provides a better estimate of the root. The process is repeated until a guess is obtained that results in an f(x) that is close to zero.

Such haphazard methods are obviously inefficient and inadequate for the requirements of engineering practice. The techniques described in Part Two represent alternatives that are also approximate but employ systematic strategies to home in on the true root. As elaborated on in the following pages, the combination of these systematic methods and computers makes the solution of most applied roots-of-equations problems a simple and efficient task.

### PT2.1.2 Roots of Equations and Engineering Practice

Although they arise in other problem contexts, roots of equations frequently occur in the area of engineering design. Table PT2.1 lists several fundamental principles that are routinely used in design work. As introduced in Chap. 1, mathematical equations or models derived from these principles are employed to predict dependent variables as a function of independent variables, forcing functions, and parameters. Note that in each case, the dependent variables reflect the state or performance of the system, whereas the parameters represent its properties or composition.

An example of such a model is the equation, derived from Newton's second law, used in Chap. 1 for the parachutist's velocity:

```
v = \frac{gm}{c} (1 - e^{-(c/m)t}) (PT2.3)
```

fundamental principles used in engineering design problems.

| Fundamental Principle | Dependent Variable | Independent Variable | Parameters |
|---|---|---|---|
| Heat balance | Temperature | Time and position | Thermal properties of material and geometry of system |
| Mass balance | Concentration or quantity of mass | Time and position | Chemical behavior of material, mass transfer coefficients, and geometry of system |
| Force balance | Magnitude and direction of forces | Time and position | Strength of material, structural properties, and geometry of system |
| Energy balance | Changes in the kinetic- and potential-energy states of the system | Time and position | Thermal properties of material, mass of system, and system geometry |
| Newton's laws of motion | Acceleration, velocity, or location | Time and position | Mass of material, system geometry, and dissipative parameters such as friction or drag |
| Kirchhoff's laws | Currents and voltages in electric circuits | Time | Electrical properties of systems such as resistance, capacitance, and inductance |
