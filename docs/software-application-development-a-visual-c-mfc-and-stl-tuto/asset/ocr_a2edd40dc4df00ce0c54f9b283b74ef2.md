The functional operation vector is obtained by allowing each block to execute its `OperateOnData()` function given the input signal vector `x(t)`. The `OperateOnData()` function calls the `WriteDataToOutputSignal()` function to write the result of the individual block operation, `f(x(t))`, to the output connection's CSignal data member "m_pSignal". Thereafter, this result is obtained from the block's output connection via a call to `GetSignalData()` and emplaced in the system function vector `f(x(t))`.

The developer will notice the `AssignSystemEquationsSignalVector()` call being made for each entry of the block list. This is done since the functional operation vector `f(x(t))` is based on the input signal system vector `x(t)`. If the `AssignSystemEquationsSignalVector()` signal assignment function were not called, then the individual block operations would change the connection-based CSignal data, which would subsequently be operated upon by other blocks (in the `for` loop), and the functional operations would then be made upon perturbed signal data rather than the original incoming vector `x(t)`. Hence, the input arguments to the blocks and upon which the block operates need to be reset by the original incoming vector `x(t)`.

# 22.7.2.4 Newton Method Iterative Solver

The `SignalPropagationSystemOfEquations()` function calls the `NewtonSolver()` function to obtain the root, `x_sol`, which is assigned to `x(t)` that satisfies `F(x(t)) = 0`. The inner workings of the `NewtonSolver()` function simply prepare various arguments that are required by the globally convergent root-finding Newton-method-based solver, named "newt()", and its subsidiary functions, provided in Ref. [7]. For now, this is a placeholder function and will be completed, together with the aforementioned function `newt()`, in the following chapter. Hence, add a public member function to the CSystemModel class with the prototype, `int CSystemModel::NewtonSolver(int nrows, double *x_vec, int t_cnt, double t, double delta_t)`, and edit the function as shown.

```
int CSystemModel::NewtonSolver(int nrows, double *x_vec, int t_cnt,
 double t, double delta_t)
{
 int valid = 1;
 // Code to be added later.
 return valid;
}
```

# 22.7.2.5 Updating of the System Equations Signal Vector

Finally, after the Newton solver returns the vector `x(t)` that satisfies `F(x(t)) = 0`, this signal vector needs to be decomposed into its constituent component signals, `x_i(t)` for `i \in [0, s - 1]`, and assigned to the connection-based CSignal data members ("m_dSignalMatrix"). Add a public member function to the CSystemModel class with the following prototype: `int CSystemModel::AssignSystemEquationsSignalVector(double *x_vec)`. Edit the function as shown to iterate through the equation-based block list and write the signal data values to the appropriate connection-based CSignal data member.

```
int CSystemModel::AssignSystemEquationsSignalVector(double *x_vec)
{
 int i;
 int cnt = 0; // counter used to decompose system
 x_vec into cmpt vector signals x_0, x_1, .. x_s.
 int ncols = 0; // number of cols of data signal
 int nrows = 0; // number of rows of data signal
```