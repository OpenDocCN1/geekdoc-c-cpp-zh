
![](img/7c7320dd48da670d4f4cad64e5051f36_98_0.png)

Figure 4.14 Concurrent states.

![](img/7c7320dd48da670d4f4cad64e5051f36_98_1.png)

Figure 4.15

## Reference

Harel, David, On visual formalisms, Communications of the ACM, Vol. 31, No. 5, pp. 514-530, May, 1988.

## Exercises

- 1. Propose a definition for the length of a path in a graph.
- 2. What loop(s) is/are created if an edge is added between nodes n1 and n6 in the graph in Figure 4.1?
- 3. Convince yourself that 3-connectedness is an equivalence relation on the nodes of a digraph.
- 4. Compute the cyclomatic complexity for each of the structured programming constructs in Figure 4.5.
- 5. The digraphs in Figure 4.15 were obtained by adding nodes and edges to the digraph in Figure 4.3. Compute the cyclomatic complexity of each new digraph, and explain how the changes affected the complexity.
- 6. Suppose we make a graph in which nodes are people and edges correspond to some form of social interaction, such as “talks to” or “socializes with.” Find graph theory concepts that correspond to social concepts such as popularity, cliques, and hermits.

## FUNCTIONAL TESTING

## Chapter 5

## Boundary Value Testing

In Chapter 3, we saw that a function maps values from one set (its domain) to values in another set (its range) and that the domain and range can be cross products of other sets. Any program can be considered to be a function in the sense that program inputs form its domain and program outputs form its range. Input domain testing is the best-known functional testing technique. In this and the next two chapters, we examine how to use knowledge of the functional nature of a program to identify test cases for the program. Historically, this form of testing has focused on the input domain; but it is often a good supplement to apply many of these techniques to develop range-based test cases.

### 5.1 Boundary Value Analysis

For the sake of comprehensible drawings, the discussion relates to a function, F, of two variables x1 and x2. When the function F is implemented as a program, the input variables x1 and x2 will have some (possibly unstated) boundaries:

```
a ≤ x1 ≤ b
c ≤ x2 ≤ d
```

Unfortunately, the intervals [a, b] and [c, d] are referred to as the ranges of x1 and x2, so “right away we have an overloaded term. The intended meaning will always be clear from its context. Strongly typed languages (such as Ada® and Pascal) permit explicit definition of such variable ranges. In fact, part of the historical reason for strong typing was to prevent programmers from making the kinds of errors that result in faults that are easily revealed by boundary value testing. Other languages (such as COBOL, FORTRAN, and C) are not strongly typed, so boundary value testing is more appropriate for programs coded in such languages. The input space (domain) of our function F is shown in Figure 5.1. Any point within the shaded rectangle is a legitimate input to the function F.

![](img/7c7320dd48da670d4f4cad64e5051f36_103_0.png)

Figure 5.1 Input domain of a function of two variables.

Boundary value analysis focuses on the boundary of the input space to identify test cases. The rationale behind boundary value testing is that errors tend to occur near the extreme values of an input variable. Loop conditions, for example, may test for < when they should test for ≤, and counters often are “off by one.” The desktop publishing program in which this manuscript is typed has an interesting boundary value problem. Two modes of textual display are used: one indicates new pages by a dotted line, and the other displays a page image showing where the text is placed on the page. If the cursor is at the last line of a page and new text is added, an anomaly occurs: in the first mode, the new line(s) simply appear, and the dotted line (page break) is adjusted. In the page display mode, however, the new text is lost — it does not appear on either page. The U.S. Army (CECOM) made a study of its software and found that a surprising portion of faults turned out to be boundary value faults.

The basic idea of boundary value analysis is to use input variable values at their minimum, just above the minimum, a nominal value, just below their maximum, and at their maximum. A commercially available testing tool (named T) generates such test cases for a properly specified program. This tool has been successfully integrated with two popular front-end CASE tools (Teamwork from Cadre Systems, and Software through Pictures from Aonix). The T tool refers to these values as min, min+, nom, max-, and max. We will use these conventions here.

The next part of boundary value analysis is based on a critical assumption; it is known as the “single fault” assumption in reliability theory. This says that failures are only rarely the result of the simultaneous occurrence of two (or more) faults. Thus, the boundary value analysis test cases are obtained by holding the values of all but one variable at their nominal values, and letting that variable assume its extreme values. The boundary value analysis test cases for our function F of two variables (illustrated in Figure 5.2) are:

```
{<X1nom, X2min>, <X1nom, X2min+>, <X1nom, X2nom>, <X1nom, X2max->,
<X1nom, X2max>, <X1min, X2nom>, <X1min+, X2nom>, <X1nom, X2nom>,
<X1max-, X2nom>, <X1max, X2nom>}
```

![](img/7c7320dd48da670d4f4cad64e5051f36_104_0.png)

Figure 5.2 Boundary value analysis test cases for a function of two variables.

### 5.1.1 Generalizing Boundary Value Analysis

The basic boundary value analysis technique can be generalized in two ways: by the number of variables and by the kinds of ranges. Generalizing the number of variables is easy: if we have a function of n variables, we hold all but one at the nominal values and let the remaining variable assume the min, min+, nom, max-, and max values, repeating this for each variable. Thus, for a function of n variables, boundary value analysis yields 4n + 1 test cases.

Generalizing ranges depends on the nature (or more precisely, the type) of the variables themselves. In the NextDate function, for example, we have variables for the month, the day, and the year. In a FORTRAN-like language, we would most likely encode these, so that January would correspond to 1, February to 2, and so on. In a language that supports user-defined types (like Pascal or Ada), we could define the variable month as an enumerated type {Jan., Feb., ..., Dec.}. Either way, the values for min, min+, nom, max-, and max are clear from the context. When a variable has discrete, bounded values, as the variables in the commission problem have, the min, min+, nom, max-, and max are also easily determined. When no explicit bounds are present, as in the triangle problem, we usually have to create “artificial” bounds. The lower bound of side lengths is clearly 1 (a negative side length is silly), but what might we do for an upper bound? By default, the largest representable integer (called MAXINT in some languages) is one possibility; or we might impose an arbitrary upper limit such as 200 or 2000.

Boundary value analysis does not make much sense for Boolean variables; the extreme values are TRUE and FALSE, but no clear choice is available for the remaining three. We will see in Chapter 7 that Boolean variables lend themselves to decision table-based testing. Logical variables also present a problem for boundary value analysis. In the ATM example, a customer’s PIN is a logical variable, as is the transaction type (deposit, withdrawal, or inquiry). We could “go through the motions” of boundary value analysis testing for such variables, but the exercise is not very satisfying to the “tester’s intuition.”

### 5.1.2 Limitations of Boundary Value Analysis

Boundary value analysis works well when the program to be tested is a function of several independent variables that represent bounded physical quantities. The key words here are independent and physical quantities. A quick look at the boundary value analysis test cases for NextDate (in Section 5.5) shows them to be inadequate. Very little stress occurs on February and on leap years, for example. The real problem here is that interesting dependencies exist among the month, day, and year variables. Boundary value analysis presumes the variables to be truly independent. Even so, boundary value analysis happens to catch end-of-month and end-of-year faults. Boundary value analysis test cases are derived from the extrema of bounded, independent variables that refer to physical quantities, with no consideration of the nature of the function, nor of the semantic meaning of the variables. We see boundary value analysis test cases to be rudimentary because they are obtained with very little insight and imagination. As with so many things, you get what you pay for.

The physical quantity criterion is equally important. When a variable refers to a physical quantity, such as temperature, pressure, air speed, angle of attack, load, and so forth, physical boundaries can be extremely important. (In an interesting example of this, Sky Harbor International Airport in Phoenix had to close on June 26, 1992, because the air temperature was 122°F. Aircraft pilots were unable to make certain instrument settings before take-off: the instruments could only accept a maximum air temperature of 120°F.) In another case, a medical analysis system uses stepper motors to position a carousel of samples to be analyzed. It turns out that the mechanics of moving the carousel back to the starting cell often causes the robot arm to miss the first cell.

As an example of logical (versus physical) variables, we might look at PINs or telephone numbers. It is hard to imagine what faults might be revealed by PINs of 0000, 0001, 5000, 9998, and 9999.

### 5.2 Robustness Testing

Robustness testing is a simple extension of boundary value analysis: in addition to the five boundary value analysis values of a variable, we see what happens when the extrema are exceeded with a value slightly greater than the maximum (max+) and a value slightly less than the minimum (min-). Robustness test cases for our continuing example are shown in Figure 5.3.

Most of the discussion of boundary value analysis applies directly to robustness testing, especially the generalizations and limitations. The most interesting part of robustness testing is not with the inputs, but with the expected outputs. What happens when a physical quantity exceeds its maximum? If it is the angle of attack of an airplane wing, the aircraft might stall. If it is the load capacity of a public elevator, we hope nothing special would happen. If it is a date, like May 32, we would expect an error message. The main value of robustness testing is that it forces attention on exception handling. With strongly typed languages, robustness testing may be very awkward. In Pascal, for example, if a variable is defined to be within a certain range, values outside that range result in run-time errors that abort normal execution. This raises an interesting question of imple-
