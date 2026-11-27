# 22 Preparation for Feedback-Based Signal Propagation

# 22.1 INTRODUCTION

Direct signal propagation in the absence of a feedback loop was introduced in Chapter 19 and was implemented through the execution of the CSystemModel function SignalPropagationDirect(), which calls the CBlock function OperateOnData() for each block that generates output. This method of signal propagation was continued in Chapter 21, where further OperateOnData() functions were provided to result in simple signal output for the Constant, Linear Function, and Signal Generator (Source) blocks; the Divide, Gain, and Sum (Mathematical Operations) blocks; and the Derivative and Integrator (Continuous) blocks, where the Output (Sink) block displays the propagated signals as graphs in a View window.

However, the direct signal propagation approach is complicated by the presence of a feedback or algebraic loop, where as discussed earlier, the input of a block depends, usually indirectly, on its own output. In this case, a set of equations representing the block operations are to be constructed and computed simultaneously, either as a linear or a nonlinear system, depending on the type of block operations involved.

# 22.2 LINEAR SYSTEMS

Linear systems were introduced in Chapter 19 and are those to which the principle of superposition applies [1] and, in particular, satisfy the additivity property and scaling and homogeneity property [2]. Consider the simple linear system with Linear Function, Sum, Gain, and Output blocks shown in Figure 22.1: block functional operations are denoted f<sub>i</sub>(t), operating at the current time point t ∈ [t<sub>0</sub>, t<sub>f</sub>] of the simulation, where t<sub>0</sub> and t<sub>f</sub> are the initial and final time points, respectively; signal values are denoted x<sub>i</sub>; and block numbers i ∈ [0, n - 1] are shown beneath the blocks for a total of n blocks.

The block equations for this model may be written as

```
x<sub>0</sub> = f<sub>0</sub>(t)

x<sub>1</sub> = f<sub>1</sub>(x<sub>0</sub>, x<sub>3</sub>) = x<sub>0</sub> + x<sub>3</sub>

x<sub>2</sub> = f<sub>2</sub>(x<sub>1</sub>) = k<sub>2</sub>x<sub>1</sub>

x<sub>3</sub> = f<sub>3</sub>(x<sub>2</sub>) = k<sub>3</sub>x<sub>2</sub>
```