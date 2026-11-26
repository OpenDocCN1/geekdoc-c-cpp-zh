+   1 Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
+   2 Anticipated and Unlikely Changes . . . . . . . . . . . . . . . . . . 3
+   2.1 Anticipated Changes . . . . . . . . . . . . . . . . . . . . . . . . . 3
+   2.2 Unlikely Changes . . . . . . . . . . . . . . . . . . . . . . . . . . 3
+   3 Module Hierarchy . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
+   4 Connection Between Requirements and Design . . . . . . . . . . . . 4
+   5 Module Decomposition . . . . . . . . . . . . . . . . . . . . . . . . 5
+   5.1 Hardware Hiding Modules (M1) . . . . . . . . . . . . . . . . . . . 5
+   5.2 Behavior-Hiding Module . . . . . . . . . . . . . . . . . . . . . . . 5
+   5.2.1 Input Format Module (M2) . . . . . . . . . . . . . . . . . . . . 5
+   5.2.2 Input Format Module (M3) . . . . . . . . . . . . . . . . . . . . 6
+   5.2.3 Input Format Module (M4) . . . . . . . . . . . . . . . . . . . . 6
+   5.2.4 Calculation Related Module (M5) . . . . . . . . . . . . . . . . . 6
+   5.2.5 Another Calculation Related Module (M6) . . . . . . . . . . . . 7
+   5.2.6 Control Module (M7) . . . . . . . . . . . . . . . . . . . . . . . 7
+   5.3 Software Decision Module . . . . . . . . . . . . . . . . . . . . . 7
+   5.3.1 Data Structure Module (M8) . . . . . . . . . . . . . . . . . . . 7
+   5.3.2 Solver Module (M9) . . . . . . . . . . . . . . . . . . . . . . . 7
+   5.3.3 Plotting or Visualizing Module (M10) . . . . . . . . . . . . . . 8
+   6 Traceability Matrix . . . . . . . . . . . . . . . . . . . . . . . . . 8
+   7 Use Hierarchy Between Modules . . . . . . . . . . . . . . . . . . . 9

Figure 2.4: Proposed MG table of contents.

with equations. The specification needs to clearly define all parameters, since an unclear description of the parameters is one cause of reusability issues for libraries [65]. To assist with interface design, one can take inspiration from the common design idioms for the structures of set, sequence and tuple [75, p. 82-83]. In addition, the designer should keep in mind the following interface quality criteria: consistent, essential, general, minimal and opaque [75, p. 83].

# 2.2.6 Code

Comments can improve understandability, since comments “aid the understanding of a program by briefly pointing out salient details or by providing a larger-scale view of the proceedings” [82]. Comments should not describe details of how an algorithm is implemented, but instead focus on what the algorithm does and the strategy behind it. Writing comments is one of the best practices identified for scientific software by Wilson et al. [117]. As said by Wilson et al., scientific software developers should aim to “write programs for people, not computers” and “[t]he best way to create and maintain reference documentation is to embed the documentation for a piece of software in that software” [117]. Literate Programming (LP) [84] is an approach that takes these ideas to their logical conclusion.