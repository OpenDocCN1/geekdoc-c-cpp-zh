| Algorithm | Description |
| :--- | :--- |
| Equivalence change: for a legal and unreduced sequence | Make a previously legal and reduced (hence extended) sequence reduced, and make all corresponding changes to the resulting enumeration. |
| Equivalence change: for a legal and reduced sequence; make it unreduced | Make a previously legal and unreduced sequence reduced, and make all corresponding changes to the resulting enumeration. |
| Response change: from illegal to legal | Make a previously illegal sequence legal, and make all corresponding changes to the resulting enumeration. |
| Forward reduction | Simulate the effect of "forward reducing" a prior legal and unreduced sequence to a later legal and unreduced sequence in length-lexicographical order, and make all corresponding changes to the resulting enumeration. (In the enumeration after the change all reductions are still to prior sequences by the enumeration rules.) |

![](bbox=[0.5, 0.12, 0.9, 0.36])

# 4 Case studies

We performed case studies on five published applications:

+   - An automotive lighting system (ALS) [1]
+   - A car door mirror electronic control unit (CDMECU) [6]
+   - An insulin pump controller software (IPC) [29]
+   - A mine pump controller software (MPC) [17]
+   - A piece of the satellite operations software (SOS) [28]

In each case study we applied sequence-based specification on two subsets of stimuli focusing on different system boundaries that cover the complete stimulus set for each application, and merged the specifications using the theory we have developed and the tool support.

Figure 2 shows the enumeration statistics for the five case studies before and after the merge. For each of the two enumerations (sub-specifications) before the merge, we recorded the number of stimuli, the termination enumeration length (i.e., at which length the enumeration sub-specification terminates with completion), how many stimulus sequences are extended (i.e., the number of both legal and unreduced sequences in the enumeration / sub-specification), and how many stimulus sequences are analyzed (i.e., the total number of enumerated sequences in the enumeration / sub-specification). For the enumeration (specification) after the merge (after the consolidation of redundant states but before state splitting and the definition of any highlighted new extensions) we recorded the number of stimulus sequences that need to be defined at the top level (which might get further extended). Merging works correctly as expected for all the case studies.

Figure 3 details for each case study how we divided up the system boundary (to determine the inputs that need to be included in each sub-specification). Selection of the system boundary for sub-specifications is in all cases intuitive and application-specific. It also lists for each case study in the merging process whether there is any consolidation of redundant states, state splitting, and application of forward reductions, and if so how much is handled by the built-in change algorithms. These steps in the merging process work correctly as expected for all the case studies, although the need for such considerations depends on the application.

Figure 4 shows the final enumeration statistics for each