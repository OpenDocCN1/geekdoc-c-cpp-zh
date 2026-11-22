We know that:

$$ \int_0^1 \frac{4.0}{(1+x^2)} dx = \pi $$

![](bbox=[0.48, 0.1, 0.75, 0.38])

We can approximate the integral as a sum of rectangles:

$$ \sum_{i=0}^{N} F(x_i)\Delta x = \pi $$

Where each rectangle has width $\Delta x$ and height $F(x)$ at the middle of interval $i$.

Parallel Sections: {1} {2} {1} {2}
Loop Iterations: {0} {1}

**FIGURE 8-2:** Calculating pi

Because of the programming errors in the code, the program will not run correctly. Figure 8-3 shows the output from the program once you have corrected all the errors.

![](bbox=[0.14, 0.54, 0.46, 0.65])

**FIGURE 8-3:** The output window of the application

# # DETECTING DEADLOCKS

Detecting deadlocks using Inspector XE is straightforward. Even if a deadlock does not actually happen, you should be able to detect it — that is, as long as you have executed the code path on which the deadlock resides.

When you run the pi program from Listing 8-4, you will see that the log reports a deadlock, as shown in Figure 8-4.

The Summary window shows the results of running a Detect Deadlocks analysis on the code from Listing 8-4 in more detail (see Figure 8-5). The two reported problems, P1 and P2, are related. P2 is a deadlock and is caused by the lock hierarchy violation, as reported in problem P1. The snippets of code in the Code Locations pane show the source of the P2 deadlock problem. In total, six observations associated with the deadlock are detected, and are labeled X7 to X12.