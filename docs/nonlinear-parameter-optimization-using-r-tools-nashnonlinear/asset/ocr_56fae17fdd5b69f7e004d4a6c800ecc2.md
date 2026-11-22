+   • It requires generally quite a lot of work to abstract the optimizer from the surrounding infrastructure and context in such packages.

+   • The interests and focus of the package developer are generally on the particular problems of their domain of work. The optimizer may be well constructed for that domain but risky to use in other areas.

+   • For similar reasons, the provenance and documentation of the optimizer may be unclear.

Moreover, I am unapologetic about favoring packages that are written entirely in R and which present themselves as simply and generally as possible. This focus is partly due to a level of laziness – I do not enjoy digging through difficult and opaque documentation with idiosyncratic vocabulary. However, I am also convinced that there are far too many situations where using programs written in languages other than R gives rise to errors in interfacing or leaves unsuitable controls in place in the non-R code. Furthermore, it is difficult to pin down the provenance of the codes, even though R does very well in documenting its origins.

For example, in the case of the optimizer L-BFGS-B, a search through the source package yields the routine lbfgs.c that has a comment that it is “version 2.3”. Yet the web page of the original authors (http://www.ece. ~northwestern.edu/nocedal/lbfgsb.html) shows only versions 2.1 (1997) and 3.0 (2011). Moreover, both these are in Fortran not C. There are notes in the R source in various places that code has been converted from Fortran to C using a program called f2c (Feldman et al. 1991). It seems likely that a partially updated version of the Fortran code was converted to C in the late 1990s.

I can sympathize with the difficulty of choosing, converting, and interfacing a complicated program such as L-BFGS-B for use in R. Further, I can appreciate why developers would prefer to not have to reimplement the method in R itself. However, I have found that once a code is in R, and especially if the coding is kept plain – I often use the adjective pedestrian – it is much much easier to find and fix bugs, to adjust the code to particular situations, or to improve it as new ideas become current.

# 3.3 Software issues

There are rather a lot of software issues that arise in connection with attempted computational solution of optimization problems:

+   • Specifying the objective and constraints to the optimizer

+   • Communicating exogenous data to problem definition functions

+   • Masked (i.e., temporarily fixed) optimization parameters

+   • Dealing with inadmissible results