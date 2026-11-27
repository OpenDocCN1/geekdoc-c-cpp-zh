
to reason about logical dependencies. If we think about this problem, we can identify two rules:

- If node C is traversed, then we must traverse node H.
- If node D is traversed, then we must traverse node G.

Taken together, these rules, in conjunction with McCabe's baseline method, will yield the following feasible basis path set. Notice that logical dependencies reduce the size of a basis set when basis paths must be feasible.

| Path | Sequence | Type |
| :--- | :--- | :--- |
| p1 | A-B-C-E-F-H-J-K-M-N-O-Last | Scalene |
| p6 | A-B-D-E-F-G-O-Last | Not a triangle |
| p4 | A-B-C-E-F-H-I-N-O-Last | Equilateral |
| p5 | A-B-C-E-F-H-J-L-M-N-O-Last | Isosceles |

The triangle problem is atypical in that no loops occur. The program has only 8 topologically possible paths; and of these, only the four basis paths listed above are feasible. Thus, for this special case, we arrive at the same test cases as we did with special value testing and output range testing.

For a more positive observation, basis path coverage guarantees DD-Path coverage: the process of flipping decisions guarantees that every decision outcome is traversed, which is the same as DD-Path coverage. We see this by example from the incidence matrix description of basis paths and in our triangle program feasible basis paths. We could push this a step further and observe that the set of DD-Paths acts like a basis because any program path can be expressed as a linear combination of DD-Paths.

### 9.3.3 Essential Complexity

Part of McCabe's work on cyclomatic complexity does more to improve programming than testing. In this section we take a quick look at this elegant blend of graph theory, structured programming, and the implications these have for testing. This whole package centers on the notion of essential complexity (McCabe, 1982), which is only the cyclomatic complexity of yet another form of condensation graph. Recall that condensation graphs are a way of simplifying an existing graph; so far, our simplifications have been based on removing either strong components or DD-Paths. Here, we condense around the structured programming constructs, which are repeated as Figure 9.8.

The basic idea is to look for the graph of one of the structured programming constructs, collapse it into a single node, and repeat until no more structured programming constructs can be found. This process is followed in Figures 9.9 and 9.10, which starts with the DD-Path graph of the pseudocode triangle program. The if-then-else construct involving nodes A, B, C, and D is condensed into node a, and then the three if-then constructs are condensed onto nodes b, c, and d. The remaining if-then-else (which corresponds to the IF IsATriangle statement) is condensed into node e, resulting in a condensed graph with cyclomatic complexity

![](img/7c7320dd48da670d4f4cad64e5051f36_174_0.png)

Figure 9.8 Structured programming constructs.

![](img/7c7320dd48da670d4f4cad64e5051f36_174_1.png)

Figure 9.9 Condensing with respect to the structured programming constructs.

![](img/7c7320dd48da670d4f4cad64e5051f36_175_0.png)

Figure 9.10 Condensing with respect to the structured programming constructs (continued).

V(G) = 1. In general, when a program is well structured (i.e., is composed solely of the structured programming constructs), it can always be reduced to a graph with one path.

The graph in Figure 9.6 cannot be reduced in this way (try it!). The loop with nodes B and C cannot be condensed because of the edge from B to E. Similarly, nodes D, E, and F look like an if-then construct; but the edge from B to E violates the structure. McCabe went on to find elemental “unstructures” that violate the precepts of structured programming (McCabe, 1976). These are shown in Figure 9.11.

Each of these “unstructures” contains three distinct paths, as opposed to the two paths present in the corresponding structured programming constructs; so one conclusion is that such violations increase cyclomatic complexity. The *pièce de résistance* of McCabe’s analysis is that these unstructures cannot occur by themselves: if one occurs in a program, there must be at least one more, so a program cannot be only slightly unstructured. Because these increase cyclomatic complexity, the minimum number of test cases is thereby increased. In the next chapter, we will see that the unstructures have interesting implications for dataflow testing.

The bottom line for testers is this: programs with high cyclomatic complexity require more testing. Of the organizations that use the cyclomatic complexity metric, most set some guideline for maximum acceptable complexity; V(G) = 10 is a common choice. What happens if a unit has a higher complexity? Two possibilities: either simplify the unit or plan to do more testing. If the unit is well structured, its essential complexity is 1; so it can be simplified easily. If the unit has an essential complexity that exceeds the guidelines, often the best choice is to eliminate the unstructures.

## 9.4 Guidelines and Observations

In our study of functional testing, we observed that gaps and redundancies can both exist and, at the same time, cannot be recognized. The problem was that functional testing removes us too far from the code. The path testing approaches to structural testing represent the case where the pendulum has swung too far the other way: moving from code to directed graph representations and program path formulations obscures important information that is present in the code, in particular the distinction between feasible and infeasible paths. In the next chapter, we look at dataflow-based testing. These techniques move closer to the code, so the pendulum will swing back from the path analysis extreme.

McCabe was partly right when he observed, “It is important to understand that these are purely criteria that measure the quality of testing, and not a procedure to identify test cases” (McCabe, 1982). He was referring to the DD-Path coverage metric (which is equivalent to the predicate outcome metric) and the cyclomatic complexity metric (which requires at least the cyclomatic number of distinct program paths must be traversed). Basis path testing therefore gives us a lower boundary on how much testing is necessary.

Path-based testing also provides us with a set of metrics that act as cross-checks on functional testing. We can use these metrics to resolve the gaps and redundancies question. When we find that the same program path is traversed

![](img/7c7320dd48da670d4f4cad64e5051f36_177_0.png)

Figure 9.12 Feasible and topologically possible paths.

by several functional test cases, we suspect that this redundancy is not revealing new faults. When we fail to attain DD-Path coverage, we know that there are gaps in the functional test cases. As an example, suppose we have a program that contains extensive error handling, and we test it with boundary value test cases (min, min+, nom, max-, and max). Because these are all permissible values, DD-Paths corresponding to the error-handling code will not be traversed. If we add test cases derived from robustness testing or traditional equivalence class testing, the DD-Path coverage will improve. Beyond this rather obvious use of coverage metrics, an opportunity exists for real testing craftsmanship. The coverage metrics in Table 9.2 can operate in two ways: as a blanket mandated standard (e.g., all units shall be tested to attain full DD-Path coverage) or as mechanism to selectively test portions of code more rigorously than others. We might choose multiple-condition coverage for modules with complex logic, while those with extensive iteration might be tested in terms of the loop coverage techniques. This is probably the best view of structural testing: use the properties of the source code to identify appropriate coverage metrics, and then use these as a cross-check on functional test cases. When the desired coverage is not attained, follow interesting paths to identify additional (special value) test cases.

This is a good place to revisit the Venn diagram view of testing that we used in Chapter 1. Figure 9.12 shows the relationship among specified behaviors (set S), programmed behaviors (set P), and topologically feasible paths in a program (set T). As usual, region 1 is the most desirable — it contains specified behaviors that are implemented by feasible paths. By definition, every feasible path is topologically possible; so the shaded portion (regions 2 and 6) of the set P must be empty. Region 3 contains feasible paths that correspond to unspecified behaviors. Such extra functionality needs to be examined: if useful, the specification should be changed; otherwise, these feasible paths should be removed. Regions 4 and 7 contain the infeasible paths; of these, region 4 is problematic. Region 4 refers to specified behaviors that have almost been implemented — topologically possible yet infeasible program paths. This region very likely corresponds to coding errors, where changes are needed to make the paths feasible. Region 5 still corresponds to specified behaviors that have not been implemented. Path-
