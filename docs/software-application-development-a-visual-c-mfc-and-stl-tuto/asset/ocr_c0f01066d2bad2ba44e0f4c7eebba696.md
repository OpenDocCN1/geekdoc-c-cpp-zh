# 22.7.1.8 Resetting of States

Before the function returns, the blocks with memory need to have allocated memory deallocated and some of their variables reset: this is performed via the call to ResetMemoryBasedBlockData() (introduced in the previous chapter). In addition, signal data need to be reset via a call to ResetSignalData(), since if a new simulation is started, the old (final) signal data should not be used as the initial signal values, but rather, new preliminary signals need to be generated based upon the block dialog window parameter values. Furthermore, the “reference-from” ports of potentially secondary connections emanating from a primary connection’s bend point are set back to NULL (since they are not physically connected to a port) to leave the program state as it was prior to entry into the function. Finally, memory allocated for the vector x(t) is deallocated.

# 22.7.2 Additional Functions Required to Compute a Model with Feedback Loops

The developer will have noticed the requirement of the following functions in either the SignalPropagationSystemOfEquations() function or those related to the Newton Solver() function; these are now added to the project:

+   1. DetermineSystemEquationsDataDimensions()
+   2. DetermineSystemEquationsSignalVector()
+   3. DetermineSystemEquationsFunctionOperationVector()
+   4. NetwonSolver()
+   5. AssignSystemEquationsSignalVector()

# 22.7.2.1 Determining the System Equations Data Dimensions

The DetermineSystemEquationsDataDimensions() function is used to firstly check that all connection-based CSystem data x(t), for i ∈ [0, s − 1], are column vectors and then to determine the (common) total number of rows of data for the system vectors: x(t), f(x(t)), and F(x(t)) of (22.24). Hence, add a public member function to the CSystemModel class with the prototype int CSystemModel::DetermineSystemEquationsDataDimensions(int &nrows_total, int &ncols_total). Edit the function as shown to check the dimensionality of signal data and to determine the dimensions of the system vectors.

```
```cpp
int CSystemModel::DetermineSystemEquationsDataDimensions(int &nrows_total,
int &ncols_total)
{
    int ncols = 0; // ncols of system equations
    vector x or fn f(x) (should be 1 col only)
    int nrows = 0; // nrows of system equations
    vector x or fn f(x)
    int valid = 0; // validity of data dimensions
    CStringsMsg; // string to be displayed
    CString msgTemp; // temp msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nfDhelp = 0; // help context ID for the msg.
    list<CBlock*> equ_blk_list; // block list of non-output
    blocks
    list<CBlock*>::iterator it_blk; // iterator for list
    of CBlock ptrs.
    list<CConnection*>::iterator it_con; // iterator for list of
    CConnection ptrs.
    vector<CPort*>::iterator it_port; // iterator for vector of
    CPort ptrs.
}
```
```