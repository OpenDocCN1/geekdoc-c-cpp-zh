Boehm developed a hierarchy of three cost models: basic, intermediate, and advanced. We describe the basic and intermediate models briefly in this section but will ignore the advanced model, referring the reader to Boehm's original book.

Boehm's models are based on an assessment of the size of the system to be produced. In the original COCOMO model, the first step is to estimate the size in lines of code. The assessment of the size of the project, often measured by the number of lines of code, is often made by using a “work breakdown structure”. A work breakdown structure is created as follows:

+   1. Examine the list of detailed requirements.
+   2. For each requirement, estimate the number of lines of code needed to implement the requirement.
+   3. Ignore any requirements for which an existing component can be reused as is.
+   4. Compute the total of all new lines of code.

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