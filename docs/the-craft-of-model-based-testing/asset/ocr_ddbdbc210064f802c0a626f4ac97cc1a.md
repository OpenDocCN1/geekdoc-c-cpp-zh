| Path | Description | Flowchart Symbol Sequence |
| :--- | :--- | :--- |
| 1 | Normal door close | 1, 2, 3, 4, 5, 9, 10, 20 |
| 2 | Normal door close with one intermediate stop | 1, 2, 3, 4, 5, 6, 7, 8, 4, 5, 9, 10, 20 |
| 3 | Normal door open | 1, 2, 11, 12, 13, 14, 15, 20 |
| 4 | Normal door open with one intermediate stop | 1, 2, 11, 12, 13, 12, 17, 18, 19, 12, 13, 14, 15, 20 |
| 5 | Closing door with light beam interruption | 1, 2, 3, 4, 5, 12, 13, 14, 15, 20 |

Table 2.4 contains test case information manually derived from the flowchart in Figure 2.8. The flowchart definition is problematic for the following reasons:

+   1. Input events appear both as decision outcomes and as actions (in process boxes).
+   2. Event contexts (states) appear as actions (again, in process boxes) and as decision outcomes.
+   3. There are two loops that are potentially infinite: the stopping while closing or opening.

There is no support, other than domain experience, to help identify the “next context” that results from an input event/output action pair.

# ## 2.5 Advantages and Limitations

Flowcharts have several clear advantages. Any notation that has been used for decades must have something going for it. In the case of flowcharts, it is case of comprehension. As text in process and decision boxes can be natural language, flowcharts improve understanding between customers and developers. (Even the U.S. Internal Revenue Service uses flowcharts to explain complicated parts of the tax code.) As noted earlier, flowcharts express the basic structured programming constructs. There is also an implicit, if unstated, use of memory. If a variable is given a value in a process and appears sequentially later, the value is assumed to persist. This is prominent in Figure 2.3 in which the variable “total” is defined and redefined in the looping that may occur. Any “well formed” flowchart can be coded in an imperative and structured programming language. As we have seen in our