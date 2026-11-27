
} else
{
    for(i=0; i<length_y; i++)
    {
        m_y_dot_at_t_minus_h[i] = matrix_in[0][i];
    }
}
// -- UPDATE m_y_at_t_minus_h FOR NEXT ITERATION WITH y_at_t OF
// CURRENT ITERATION.
for(i=0; i<length_y; i++)
{
    m_y_at_t_minus_h[i] = y_at_t[i];
}
// -- WRITE DATA TO OUTPUT SIGNAL TO HAVE SAME DIMS AS INPUT SIGNAL
if(nrows >= ncols)
{
    for(i=0; i<length_y; i++)
    {
        m_dMatrixOut[i][0] = y_at_t[i];
    }
}
else
{
    for(i=0; i<length_y; i++)
    {
        m_dMatrixOut[0][i] = y_at_t[i];
    }
}
valid = WriteDataToOutputSignal(m_dMatrixOut, nrows, ncols);
// m_dMatrixOut is of same dim as matrix_in
// -- MEMORY DELETE
delete [] y_at_t; // delete the y_dot array
return valid;
}

The signal input and output of a block are considered to be generated at the current time value \( t_n, n \in [0, N_y] \) e.g., for a Derivative block, if the input signal is \( f(t_n) \), then the output signal is \( f'(t_n) \). However, for the Integrator block, the expression to evaluate the numerical integral using, e.g., Euler's method (21.23), implies that the output signal \( y_{n+1} \) at \( t_{n+1} \) is a time one time-step greater than the input signal, \( y_n \), at \( t_n \). In order that all model blocks behave in a consistent manner, Euler's method is still used, but in the following form:

```
\( y_n = y_{n-1} + h f(t_{n-1}, y_{n-1}) \)
\( = y_{n-1} + \dot{y}_{n-1} \)
(21.34)
```

i.e., the current value of \( y_n \) to be sent as an output signal at \( t_n \) is a function of the previous values \( y_{n-1} \) and \( \dot{y}_{n-1} \), these must then be statically stored ("remembered") and updated appropriately. The developer will notice that the explicit time variable \( t_n \) is not actually used in the OperateOnData() function, since the input signal \( y_n (= f(t_n, y_n)) \) is already in numerical rather than analytic form and hence can be used directly.

Initially, the dimensions of the input signal are checked to make sure that it is in vector form, and then its length is determined and checked against the member variable, “m_iLength”, the length of the initial condition vector. If the vector is of the correct structure, then the member variable, “m_iNRowsOut”, used to record the number of rows of the output matrix signal is initialized; it is used for memory deallocation purposes in ResetBlockData() (to be introduced).

Thereafter a test is made to determine the number of times the OperateOnData() function is called for the current time point “t_cur”. This is the same check that was made for the Derivative block and is required since the Integrator block has memory, in that it records values at previous time points, i.e., y(t – h) and ẏ(t – h); the output y(t) is a function of these previous values. If the block were called more than once (in between time-steps) and the input signal, ẏ(t), changed, then the internal memory of the block, i.e., the values y(t – h) and ẏ(t – h), would not be those at previous time points, but rather at previous intermediate function call occasions. Hence, if the function OperateOnData() is called more than once per time-step, then the output to be generated, y(t) (recorded in “m_dMatrixOut”), is that already determined by the initial call to the function, and the function returns.

Then memory is allocated for y ≡ y_n and initially at t = 0 for “m_dMatrixOut”, y_{t-h} ≡ y_{i-1} and ẏ_{t-h} ≡ ẏ_{i-1}, where the latter two variables hold (“remember”) information generated at the previous time point t – h ≡ t_{i-1}.

Now for the first iteration, at t_0 = 0, y(t_0) = y_0, i.e., the output signal is the initial condition vector. The Euler integration recurrence method is skipped, ẏ_{t-h} is set to be the current incoming signal, i.e., ẏ_h = ẏ_0 (here the symbol ← denotes programmatic assignment), and then y_{t-h} is assigned y ≡ y_{i0}, i.e., y_{t-h} ← y_0 in preparation for the next call of the OperateOnData() function. Then, the output data are written to the output signal, i.e., at t_0 = 0, y(t_0) = y_0. So the purpose of the first call to OperateOnData() is simply to prepare variables for numerical computation at the next iteration and to generate the initial condition vector y_0 as an output signal at t_0, as shown in Figure 21.13a.

![](img/6111abe16905abce988c6281cdf49178_612_0.png)

![](img/6111abe16905abce988c6281cdf49178_612_1.png)

![](img/6111abe16905abce988c6281cdf49178_612_2.png)

FIGURE 21.13 Numerical integration operation: (a) at t_0, the initial condition vector y_0 is output and local variables updated; (b) at t_1, output y_1 is determined using the previously stored variables according to Euler’s method and the local variables updated again for the next iteration; and (c) in general, at t_i, output y_i is determined using previously stored values and the local variables are updated.

\(\dot{y}_{t-h}\) is updated with the incoming signal \(\dot{y}_t\) of the current iteration (\(t\)), i.e., \(\dot{y}_{t-h} \leftarrow \dot{y}_t\), and \(y_{t-h}\) is updated with the current output signal \(y_t\), i.e., \(y_{t-h} \leftarrow y_t\), in preparation for the next call to the function, whereupon the previously recorded \(y_{t-h}\) and \(\dot{y}_{t-h}\) values will be used to generate the next output signal, i.e., \(y_t = y_{t-h} + h\dot{y}_{t-h}\) as shown in Figure 21.13b for \(t_1\) and in general for \(t\) in Figure 21.13c.

That is, the signal \(y_t\) generated at time \(t\) makes use of the signals \(y_{t-h}\) and \(\dot{y}_{t-h}\), i.e., the stored signal output and incoming input signal at the previous time-step, respectively. Hence, the current output \(y_t\) is not dependent on the current input \(\dot{y}_t\), but \(\dot{y}_t\) is required for storage purposes at the current time-step to be used at the next time-step.

Finally, the output signal, “m_dMatrixOut”, is assigned \(y\), and written to the CConnection object’s CSignal data member, and local memory is deleted.

### 21.7.5.2 Addition of the EulerMethod() Function

The OperateOnData() function makes use of the first-order Euler integration method as shown earlier. Add a public member function to the CIntegratorBlock class with the prototype: int CIntegratorBlock::EulerMethod(double \*y_at_t, double \*m_y_at_t_minus_h, double \*m_y_dot_at_t_minus_h, double delta_t, int length_y). Edit the code as shown in the following to perform one step of Euler’s method (21.34).

```
int CIntegratorBlock::EulerMethod(double *y_at_t, double *m_y_at_t_minus_h,
                                      double *m_y_dot_at_t_minus_h, double delta_t, int length_y)
{
    int i;

    // Euler's Method: y_i = y_i-1 + h*y_dot_i-1
    // for(i=0; i<length_y; i++)
    {
        y_at_t[i] = m_y_at_t_minus_h[i] + delta_t*m_y_dot_at_t_minus_h[i];
    }

    return 0;
}
```

Euler's method determines the state value \(y\), given the state value and its derivative at the previous time-step, \(y_{t-h}\) and \(\dot{y}_{t-h} (= f(t - h, y_{t-h}))\), respectively, and the time-step size \(h = \Delta t\), i.e.,

\(y_t = y_{t-h} + h\dot{y}_{t-h}\) (21.35)

for \(t \in [0, N]\). Only one step is being made and only \(y\) is being evaluated.

At this stage, only Euler's method has been provided; methods of higher order, e.g., the fourth-order Runge-Kutta method, will be written and added to the project in future.

### 21.7.5.3 Addition of the GetIntegrationMethod() Function

The developer will have noticed the call to GetIntegrationMethod() made upon the CSystemModel object, “m_SystemModel”, in the CIntegratorBlock::OperateOnData() function mentioned earlier. Hence, add a public constant member method to the CSystemModel class with the prototype: CString CSystemModel::GetIntegrationMethod(void) const.

Edit the function as shown in the following to simply return the value of the CString variable, “m_strIntegrationMethod”, of the CSystemModel class. The developer will notice that the numerical integration method-related variables are stored in the CSystemModel class rather than the CIntegratorBlock class; the latter holds the initial condition vector.

```
CString CSystemModel::GetIntegrationMethod() const
{
    return m_strIntegrationMethod;
}
```

### 21.7.5.4 Addition of Class Member Variables and Their Initialization

The developer will have noticed the member variables that are used in the OperateOnData() function mentioned earlier. These need to be added to the CIntegratorBlock class and initialized in the constructor function:

- 1. Add a private integer variable, “m_iNcallsPerTimeCnt”, to record the number of times a function is called per time point (“t_cnt”) of the simulation.
- 2. Add a integer variable, “m_i_t_cnt_ref”, to keep track of the current time point of the simulation (“t_cnt”).
- 3. Add a private variable, “m_y_at_t_minus_h”, of type double*, to record y(t – h).
- 4. Add a private variable, “m_y_dot_at_t_minus_h”, of type double*, to record y(t – h).
- 5. Add a variable, “m_dMatrixOut”, of type double**, to record the output signal (stored in a matrix).
- 6. Add a private integer variable, “m_iNrowsOut”, to record the number of rows of the signal matrix, “m_dMatrixOut”; this is used for memory deletion purposes.
- 7. Finally, initialize these member variables as shown (in bold) in the CIntegratorBlock constructor; the rest of the constructor remains unchanged as denoted by the ellipsis, “...”.

```
CIntegratorBlock::CIntegratorBlock (CSystemModel *pParentSystemModel,
CPoint blk_posn, EBlockShape e_blk_shape):
CBlock (pParentSystemModel, blk_posn, e_blk_shape)
{
    //
    // Set memory based vars.
    m_iNcallsPerTimeCnt = 0; // no. of times the fn is called per t_cnt (time point)
    m_iNrowsOut = 0; // no. of rows of output matrix signal
    m_i_t_cnt_ref = 0; // ref time cnt
    m_dMatrixOut = NULL; // output matrix signal
    m_y_at_t_minus_h = NULL; // y(t-h)
    m_y_dot_at_t_minus_h = NULL; // y_dot (t-h)
}
```

### 21.7.5.5 Addition of a ResetBlockData() Function

At the end of each simulation, the memory that was allocated within the OperateOnData() function now needs to be deallocated and some of the member variables reset. Hence, add a public virtual member function to the CIntegratorBlock class with the prototype, virtual void
