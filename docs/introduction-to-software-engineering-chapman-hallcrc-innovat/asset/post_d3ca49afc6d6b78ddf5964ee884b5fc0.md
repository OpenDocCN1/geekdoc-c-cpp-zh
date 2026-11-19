
![](img/6aa418b527f154149be108dbc7a8d173_99_0.png)

FIGURE 2.2 A scatter diagram showing the relationship between project size and duration in months for the experience database of Table 2.1.

are determined from the equations

```
m = [ n (\sum x_i y_i) - (\sum x_i)(\sum y_i) ] / [ n \sum x_i^2 - (\sum x_i)^2 ]
```

and

```
b = [ n \sum (y_i) \sum (x_i^2) - \sum (x_i) \sum (x_i y_i) ] / [ n \sum (x_i)^2 - (\sum x_i)^2 ]
```

These coefficients can be calculated using the built-in formula named LINEST in Microsoft Excel. The name of the function reflects that the line computed by this formula is called the linear regression line or the "least squares fit" to the data.

In the example illustrated in Figure 2.2, the values of m and b are approximately 0.002 and 1.84, respectively, and the equation of the line is

```
y = 0.002x + 1.84
```

This formula gives an approximation to the number of months needed for a typical project within the organization of any particular size. This implies that a project of size 15,000 LOC would take approximately 32 months. (This is clearly an inefficient software development process!)

One commonly used approach to software estimation is based on the COCOMO developed by Boehm (1981) in his important book Software Engineering Economics. There are several other commonly used methodologies used for cost estimation: SEER and SLIM, both of which are embedded within complete suites of tools used for project management. For simplicity, we will not discuss them in this book.

Boehm suggests the use of a set of two formulas to compute the amount of effort (measured in person-months) and the time needed for completion of the project (measured in months). Boehm's formulas use data collected from an experience base that is a large collection of software projects in many different application domains.

Boehm developed a hierarchy of three cost models: basic, intermediate, and advanced. We describe the basic and intermediate models briefly in this section but will ignore the advanced model, referring the reader to Boehm's original book.

Boehm's models are based on an assessment of the size of the system to be produced. In the original COCOMO model, the first step is to estimate the size in lines of code. The assessment of the size of the project, often measured by the number of lines of code, is often made by using a “work breakdown structure”. A work breakdown structure is created as follows:

- 1. Examine the list of detailed requirements.
- 2. For each requirement, estimate the number of lines of code needed to implement the requirement.
- 3. Ignore any requirements for which an existing component can be reused as is.
- 4. Compute the total of all new lines of code.

This total will be used as the variable K in the COCOMO formulas. It is measured in units of thousand lines of code. The approach is called a work breakdown structure because the project is broken into smaller portions.

You might object to this estimation process, because it replaces the estimate of the size of the entire system by a total of the estimates of the sizes of the individual components of the system. However, many practitioners of this approach believe that any errors in overestimating the size of individual components are likely to be balanced by other errors underestimating the size of other components. In any event, estimating the size of project by a work breakdown structure is often used in practice.

Once the number of thousands of lines (K) has been estimated, the time and number of personnel can be estimated. We discuss the basic COCOMO model first. The formulas are

```
E = a_b x K x exp(b_b)
```

```
D = c_b x E x exp(d_b)
```

where the coefficients a_b, b_b, c_b, and d_b are based on relatively informal assessments of the relative complexity of the software. The computed quantities E and D are the amount of effort required for the project and D is the time needed for development of the project, but not maintenance.

The values of the constants a_b, b_b, c_b, and d_b should be taken from the appropriate entries in Table 2.4.

Note that the estimates for the quantities E and D are themselves based on estimates of the quantity K. Thus, it is not reasonable to expect an exact match between estimates and actual values for the size and resources needed for a project. At best, an approximation with an expected range of accuracy can be determined, and this range of allowable error is

| Software Project Type | $a_i$ | $b_i$ | $c_i$ | $d_i$ |
|---|---|---|---|---|
| Small project, with an experienced team and flexible requirements (commonly called a basic or "organic" system) | 2.4 | 1.05 | 2.5 | 0.38 |
| A system with hard real-time requirements and strict interoperability required (commonly called an "embedded" system) | 3.6 | 1.2 | 2.5 | 0.32 |
| A mixture of the other two types of projects (commonly called an "intermediate" level system) | 3.0 | 1.12 | 2.5 | 0.35 |

Source: Boehm, B, Software Engineering Economics, Prentice Hall, Englewood Cliffs, NJ, 1981.

![](img/6aa418b527f154149be108dbc7a8d173_101_0.png)

FIGURE 2.3 An attempt to fit a smooth curve to the data in the scatter diagram of Figure 2.2 using a COCOMO model approach.

heavily influenced by both the experience of the estimator and the quality of the information available in the organization for comparison with similar projects.

A typical relationship between the basic COCOMO model and some cost data is shown in Figure 2.3.

The basic COCOMO model can be extended to the "intermediate COCOMO model." The intermediate COCOMO model uses a set of "test driver attributes," which are given in Table 2.5.

The weights of these test driver attributes are to be determined by the person estimating the software's costs, based on his or her experience. The weights are then entered on a scale from 1 to 6 into a spreadsheet based on Table 2.5. The resulting sum is used to create a multiplication factor that is used to modify the results of the basic COCOMO model.

## 2.5 PROJECT SCHEDULING

Software project scheduling involves the allocation of resources to a project in a timely manner. As remarked earlier in this chapter, it is extremely inefficient to have a project that will take five years to complete and will need one thousand people at its peak and have all one thousand people on the payroll from the first day forward, when only twenty people might be needed for the first year.

The alternative is equally bad, however. If a project is severely understaffed at any critical time, it is likely to be completed much later than desired, if at all. Adding extra people late in the process usually does not help, because the more experienced project personnel

TABLE 2.5 "Test Driver Attributes" for the Intermediate COCOMO Model

| Test Driver Attribute | Weight |
|---|---|
| **Product Attributes** | |
| Reliability requirements | |
| Size of applications database | |
| Software complexity | |
| **Hardware Attributes** | |
| Run-time performance constraints | |
| Memory limitations | |
| Other processes competing for virtual memory | |
| **Personnel Attributes** | |
| Analyst experience | |
| Software engineer experience | |
| Application domain experience | |
| Virtual machine experience | |
| Programming language experience | |
| **Project Attributes** | |
| Use of software tools | |
| Use of software engineering methods | |
| Required development schedule | |
| Total | |

are forced to spend much of their time bringing up the levels of understanding of the new people. In addition, having more people always means more meetings to coordinate, as we saw in Chapter 1.

The efficiency of the system's software development is guided by its expected cost. A software economist will often have considerable experience with the pattern of staffing needed for projects of this size. He or she will often expect that the number of people employed on a software project will follow a relationship that might look something like that of Figure 2.4. The different line segments in the graph indicate different life cycle activities, each of which might require different numbers of people. Here the horizontal axis represents time and the vertical axis represents the number of personnel associated with the project between milestones.

The numbers at the beginning of the project represent the requirements team. The project size then increases to its maximum during the coding phase, which is intensive, but

![](img/6aa418b527f154149be108dbc7a8d173_102_0.png)

FIGURE 2.4 A typical pattern of project personnel over time.
