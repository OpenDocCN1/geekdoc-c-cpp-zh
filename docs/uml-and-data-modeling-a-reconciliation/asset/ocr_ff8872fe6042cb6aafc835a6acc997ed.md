# Structured Design

Based on these insights, Ed Yourdon and Larry Constantine subsequently introduced the world to *structured design*. This provided guidance for organizing programs into coherent modules. The approach addressed the problem of how to divide a large program design into digestible modules. There were three major components to the approach:

+   Begin any programming effort by designing—via a drawing—the successive levels of program structure. The drawings consist of a box for each program module and a line connecting two boxes for each subroutine call. Design the “top” module first. This consists of the calls to component modules. All next level modules are simply stubs that can be called, receive parameter values, and return dummy parameter values. Once all the problems associated with setting up these sub-routine calls have been dispensed with, flesh out the first module at the next level, and similarly call the next level of sub-routines—also initially just stubs. Write programs in the same order, fixing the structure of subroutine calls at the first level, before moving to successive levels.

The point of this is that errors in interfaces are much more difficult to identify and correct than are errors in the code carrying out the program’s functions. Address the design of those interfaces first.

+   In breaking the program into pieces, minimize *coupling*—the amount of information that must be passed from one module to another. As Messrs. Yourdon and Constantine put it, this is “the degree of interdependence between modules.”

+   At the same time, maximize *cohesion*, “how tightly bound or related its internal elements are to one another.”