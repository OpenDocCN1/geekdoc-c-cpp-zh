However, before a signal can be propagated in a direct manner, the connectivity of the model needs to be analyzed to detect the possible existence of feedback, equivalently algebraic, loops. If loops do not exist, then direct signal propagation can proceed; if they do, then an alternative method of equation computation is required, e.g., the computation of a set of simultaneous nonlinear equations (this is the subject of Chapters 22 and 23).

# 19.5 DETERMINATION OF FEEDBACK LOOPS

Consider the following diagram (Figure 19.5) showing a model with one source block, various mathematical operation blocks, two feedback loops, and two Output blocks.

Another general representation of the same model is shown in Figure 19.6 with blocks labeled A0 to J9, where the letters and numbers both represent the order in which the blocks were placed on the palette. Both letters and numbers are used to make the order of placement clear and to prevent confusion with the “0” and “1” values used to denote the state of connectivity.

The block-to-block connectivity matrix in the forward-direction sense, as represented by the direction of the existing arrows/arcs connecting the blocks, is shown in Table 19.1: “1” represents a forward connection, and an empty entry (“0” in the actual code) represents the lack of a forward connection. Rows A0 and J9 are zero rows, indicating that there are no forward proceeding connections, and hence the blocks are Output blocks. Block E4 is a source block (as shown in Figure 19.6), as represented by a null column, and is the starting point for algorithmic loop detection. The various paths through the diagram and matrix ending at either a loop-repeating block or an Output block is shown in Table 19.2.

The code introduced in this section obtains the block-to-block tours described by the connectivity matrix that end in either loop-repeated blocks or Output blocks. If no feedback loop is found, then the direct signal propagation method may be used to perform signal computation, otherwise, an alternative simultaneous equation-based method should be used.

# 19.5.1 GENERAL STEPS TO DETERMINE FEEDBACK LOOPS

The individual functions to be added to the DiagramEng project to determine feedback or algebraic loops are as listed, where specific details are provided in the sections that follow:

+   1. DetermineModelFeedbackLoops()—determines model feedback loops
+   2. SetRefFromPortOfConnectionFromBendPoint()—sets a connection reference-from port
+   3. AssignBlockConnectivityMatrixValues()—assigns matrix values 1s and 0s
+   4. DetermineLoopsFromConnectivityMatrix()—determines loops from a connectivity matrix

![](bbox=[0.18, 0.7, 0.82, 0.9])

FIGURE 19.5 Model with two feedback loops.