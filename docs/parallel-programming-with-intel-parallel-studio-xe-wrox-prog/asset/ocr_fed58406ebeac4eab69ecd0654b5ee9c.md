# ACTIVITY 10-4: RUNNING A CORRECTNESS ANALYSIS ON NQUEENS

In this activity you run a Correctness analysis on the annotated NQueens application, and then fix the errors that are detected.

+   1. Build a debug configuration of the 2_nqueens_annotated project, and run a Correctness analysis. The debug configuration solves a smaller problem to reduce the execution time: n is 8, not 13 (as is used for the release configuration).
+   2. In the Correctness Report, click each problem and scroll through the corresponding observations.
+   3. Explore the Filter pane. Click different items to see what problems are displayed, and return to all problems by clicking All.
+   4. From the Correctness Report, navigate to the Correctness Source window by clicking on a problem or an observation. Click different levels of the call stack to see the corresponding source code, and then return to the Correctness Report.
+   5. From the Correctness Report, navigate to the VS editor on the source corresponding to a problem or an observation, and then return to the Correctness Report.
+   6. Fix each problem, and then rebuild and rerun the Correctness analysis. Are all the problems gone?
+   7. Make a release build and run a Suitability analysis. Is the projected performance still good?

In the nqueens_annotated.cpp source file in the 2_nqueens_annotated project, comments and commented-out code in the solve() and setQueen() functions describe how to fix the memory reuse and data communication errors, respectively. Uncomment the code and rebuild. Run the Correctness tool again to make sure the problems were fixed.

# REPLACING ANNOTATIONS

When you have a site or sites with good predicted performance and the correctness issues have been resolved, you can convert your parallel-ready program to a true parallel program. First, choose a parallel programming model, such as one of the Intel Parallel Building Blocks, or some other approach. (See Chapter 7, “Implementing Parallelism,” for descriptions of parallel models and how to use them.) Then replace each Advisor annotation with the corresponding parallel construct. This section shows some of these mappings; Advisor documentation contains a more complete set of mappings for Intel Threading Building Blocks and Intel Cilk Plus.

# The Summary Report

Figure 10-13 shows the Summary Report, which you can display either by clicking the Summary button at the top of the Advisor window or by clicking the arrow icon for the “5. Add Parallel Framework” step in the Workflow tab.