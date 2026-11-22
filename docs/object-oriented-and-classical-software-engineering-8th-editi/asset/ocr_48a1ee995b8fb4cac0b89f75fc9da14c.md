More formally, this can be expressed as
<floating-point binary> ::= [<sign>] <bitstring> E [<sign>] <bitstring>
<sign> ::= + | -
<bitstring> ::= <bit> [<bitstring>]
<bit> ::= 0 | 1
(The notation [ . . ] denotes an optional item, and | b denotes a or b.)
Specify a finite state machine that will take as input a string of characters and determine whether that string constitutes a valid floating-point binary number.

+   12.15 Use the finite state machine approach to specify the library circulation system of Problem 8.7.
+   12.16 Show how your solution to Problem 12.15 can be used to design and implement a menu-driven product for the library circulation system (Problem 8.7).
+   12.17 Use a Petri net to specify the circulation of a single book through the library of Problem 8.7. Include operations H, C, and R in your specification.
+   12.18 You are a software engineer working for a large company that specializes in computing library systems. Your manager asks you to specify the complete library circulation system of Problem 8.7 using Z. What is your reaction?
+   12.19 Why are many software organizations reluctant to use formal specifications?
+   12.20 (Term Project) Using the technique specified by your instructor, draw up a specification document for the Chocoholics Anonymous product described in Appendix A.
+   12.21 (Term Project) Draw up a software project management plan for the Chocoholics Anonymous product described in Appendix A.
+   12.22 (Case Study) Draw up the requirements of the MSG Foundation product using the finite state machine approach.
+   12.23 (Case Study) Use the Petri net technique to specify the states through which a married couple in the MSG Foundation product passes.
+   12.24 (Case Study) Specify a portion of the MSG Foundation product using the Z constructs of Section 12.9.
+   12.25 (Case Study) The software project management plan of Section 12.15 is for a small software engineering organization consisting of three software engineers. Modify the plan so that it is appropriate for a medium-sized organization with over 1000 software engineers.
+   12.26 (Case Study) In what way would the software project management plan of Section 12.15 have to be modified if the MSG Foundation product had to be completed in only 8 weeks?
+   12.27 (Readings in Software Engineering) Your instructor will distribute copies of [Hinchey et al., 2008]. For each of the three principal co-authors (Jackson, Cousot, and Cook), state whether or not you agree with their views, giving careful reasons for your answers.

# References

+   [Abrial, 1980] J.-R. ABRIAL, “The Specification Language Z: Syntax and Semantics,” Oxford University Computing Laboratory, Programming Research Group, Oxford, UK, April 1980.
+   [Alford, 1985] M. ALFORD, “SREM at the Age of Eight: The Distributed Computing Design System,” IEEE Computer 18 (April 1985), pp. 36–46.
+   [Balzer, 1985] R. BALZER, “A 15 Year Perspective on Automatic Programming,” IEEE Transactions on Software Engineering SE–11 (November 1985), pp. 1257–68.
+   [Banks, Carson, Nelson, and Nichol, 2010] J. BANKS, J. S. CARSON, B. L. NELSON, AND D. M. NICHOL, Discrete-Event System Simulation, 5th ed., Prentice Hall, Upper Saddle River, NJ, 2010.