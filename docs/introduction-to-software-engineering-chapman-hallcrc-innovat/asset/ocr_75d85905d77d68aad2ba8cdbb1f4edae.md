| Software Project Type | $a_i$ | $b_i$ | $c_i$ | $d_i$ |
|---|---|---|---|---|
| Small project, with an experienced team and flexible requirements (commonly called a basic or "organic" system) | 2.4 | 1.05 | 2.5 | 0.38 |
| A system with hard real-time requirements and strict interoperability required (commonly called an "embedded" system) | 3.6 | 1.2 | 2.5 | 0.32 |
| A mixture of the other two types of projects (commonly called an "intermediate" level system) | 3.0 | 1.12 | 2.5 | 0.35 |

Source: Boehm, B, Software Engineering Economics, Prentice Hall, Englewood Cliffs, NJ, 1981.

Line fit plot

![](bbox=[0.25, 0.3, 0.75, 0.45])

FIGURE 2.3 An attempt to fit a smooth curve to the data in the scatter diagram of Figure 2.2 using a COCOMO model approach.

heavily influenced by both the experience of the estimator and the quality of the information available in the organization for comparison with similar projects.

A typical relationship between the basic COCOMO model and some cost data is shown in Figure 2.3.

The basic COCOMO model can be extended to the "intermediate COCOMO model." The intermediate COCOMO model uses a set of "test driver attributes," which are given in Table 2.5.

The weights of these test driver attributes are to be determined by the person estimating the software's costs, based on his or her experience. The weights are then entered on a scale from 1 to 6 into a spreadsheet based on Table 2.5. The resulting sum is used to create a multiplication factor that is used to modify the results of the basic COCOMO model.

# 2.5 PROJECT SCHEDULING

Software project scheduling involves the allocation of resources to a project in a timely manner. As remarked earlier in this chapter, it is extremely inefficient to have a project that will take five years to complete and will need one thousand people at its peak and have all one thousand people on the payroll from the first day forward, when only twenty people might be needed for the first year.

The alternative is equally bad, however. If a project is severely understaffed at any critical time, it is likely to be completed much later than desired, if at all. Adding extra people late in the process usually does not help, because the more experienced project personnel