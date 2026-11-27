
```
// -- NUMERICAL 5-POINT DERIVATIVE
// The 5-pt derivative of a fn f(t) is
// f'(t) = (-f(t+2h) + 8f(t+h) - 8f(t-h) + f(t-2h) )/12h
//
// However, f(t+h) and f(t+2h) are not available at time t, but may
// be obtained by linear extrapolation.
//
// Linear extrapolation: f(tk) = f0 + ( (f1 - f0)/(t1 - t0) )*(tk - t0)
//
// Let f(t-2h) = f0, f(t-h) = f1, f(t) = f2, f(t+h) = f3, and
// f(t+2h) = f4.
//
// Then, RTP f(t+h) = f3 and f(t+2h) = f4, in order to use the
// expression for f'(t).
//
// f3 = f1 + ( (f2 - f1)/(t2 - t1) )*(t3 - t1)
// = 2f2 - f1
//
// and
// f4 = f2 + ( (f3 - f2)/(t3 - t2) )*(t4 - t2)
// = 2f3 - f2
//
// Now upon substituting the expressions for f(t+h) = f3 and f(t+2h)
// = f4 into the definition of the derivative f'(t),
// one finds
// f'(t) = (-f(t+2h) + 8f(t+h) - 8f(t-h) + f(t-2h) )/12h
// = (-f4 + 8f3 - 8f1 + f0)/12h
// = (-2f3 - f2) + 8(2f2 - f1) - 8f1 + f0)/12h
// = (13f2 - 14f1 + f0)/12h
// = (13f(t) - 14f(t-h) + f(t-2h) )/12h
//
// Hence, if linear extrapolation is used to determine f(t+h) and
// f(t+2h) in order to determine f'(t), then the formula
// for f'(t) reduces to a fn involving known values, f(t), f(t-h) and
// f(t-2h), at the current time point t.
double f_dot_at_t; // derivative f'(t) at time t.
// 5-POINT DERIVATIVE
f_dot_at_t = (13*f_at_t - 14*m_f_at_t_minus_h + m_f_at_t_minus_2h) /
(12*delta_t);
return f_dot_at_t;
}
```

## 21.6.3.4 Addition of Class Member Variables and Their Initialization

The developer will have noticed the member variables that are used in the OperateOnData() function earlier. These need to be added to the CDerivativeBlock class and initialized in the constructor function.

- 1. Add a private integer variable, "m_iNCallsPerTimeCnt", to record the number of times a function is called per time point ("t_cnt") of the simulation.
- 2. Add a private integer variable, "m_iT_cnt_ref", to keep track of the current time point of the simulation ("t_cnt").
- 3. Add a private variable, "m_f_at_t_minus_h", of type double*, to record f(t - h).
- 4. Add a private variable, "m_f_at_t_minus_2h", of type double*, to record f(t - 2h).
- 5. Add a private variable, "m_dMatrixOut", of type double**, to record the output signal (stored in a matrix).
- 6. Add a private integer variable, "m_iNrows", to record the number of rows of the signal matrix, "m_dMatrixOut"; this is used for memory deletion purposes.
- 7. In addition, the double variable "t_step_size_h" that exists in both the CDerivativeBlock and CIntegratorBlock classes can now be removed, as it is not used in either.
- 8. Finally, initialize these member variables as shown (in bold) in the CDerivativeBlock constructor; the rest of the constructor remains unchanged as denoted by the ellipsis, "...".

```cpp
CDerivativeBlock::CDerivativeBlock(CSystemModel *pParentSystemModel,
                                   CPoint blk_posn, EBlockShape e_blk_shape) :
    CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
    ...
    // Set memory based vars.
    m_iNCallsPerTimeCnt = 0;   // no. of times the fn is called per t_cnt
                               // (time point)
    m_iNrows = 0;              // no. of rows of output matrix signal
    m_iT_cnt_ref = 0;          // ref time cnt
    m_f_at_t_minus_2h = NULL;  // f(t-2h)
    m_f_at_t_minus_h = NULL;   // f(t-h)
    m_dMatrixOut = NULL;       // matrix output signal
}
```

## 21.6.3.5 Addition of a ResetBlockData() Function

At the end of each simulation, the memory that was allocated within the OperateOnData() function now needs to be deallocated and some of the member variables reset. This resetting of block-based data may need to be performed by other blocks, e.g., the Integrator block (to be added), which is also a memory-based block and will need its memory deallocated and variables reinitialized. Hence, a virtual ResetBlockData() function is required in the CBlock class and is to be overridden by CBlock-derived class implementations.

Add a public virtual member function to the CBlock class with the prototype, virtual void CBlock::ResetBlockData(void), and edit it as shown to display a simple message.

```cpp
void CBlock::ResetBlockData(void)
{
    // This fn has been made virtual and is to be overridden by all
    // derived CBlock classes.

    //AfxMessageBox("\n CBlock::ResetBlockData() \n", MB_OK, 0);

    return;
}
```

Now add a public virtual member function to the CDerivativeBlock class with the prototype, virtual void CDerivativeBlock::ResetBlockData(void), and edit it as shown to deallocate memory and reset member variables.

```cpp
void CDerivativeBlock::ResetBlockData()
{
    int i;

    // Reinitialize member vars
    m_iNCallsPerTimeCnt = 0;   // no. of times the fn is called per t_cnt
                               // (time point)
    m_iT_cnt_ref = 0;          // ref time cnt
    // MEMORY DELETE
    if (m_dMatrixOut != NULL)
    {
        for(i=0; i<m_iNrows; i++)
        {
            delete [] m_dMatrixOut[i]; // delete the row arrays
        }
        delete [] m_dMatrixOut;    // delete the array (column vector) holding the row arrays
        m_dMatrixOut = NULL;
    }
    if(m_f_at_t_minus_h != NULL)
    {
        delete [] m_f_at_t_minus_h;    // delete member var array f(t-h) holding all signal's f(t-h) values
        m_f_at_t_minus_h = NULL;
    }
    if(m_f_at_t_minus_2h != NULL)
    {
        delete [] m_f_at_t_minus_2h;    // delete member var array f(t-2h) holding all signal's f(t-2h) values
        m_f_at_t_minus_2h = NULL;
    }
}
```

The CDerivativeBlock::ResetBlockData() function is to be called at the end of each simulation (see Section 21.6.3.6), in which case all memory would be deleted and member variables reinitialized. For completeness, the ResetBlockData() function may also be called from the CDerivativeBlock::~CDerivativeBlock() destructor function as shown in the following. This is not explicitly necessary but placed here in case the code structure changes in future.

```cpp
CDerivativeBlock::~CDerivativeBlock(void)
{
    // Reset block data
    ResetBlockData();    // reset: m_f_at_t_minus_h, m_f_at_t_minus_2h, m_dMatrixOut
}
```

## 21.6.3.6 Addition of a ResetMemoryBasedBlockData() Function

Now that the ResetBlockData() function for the CDerivativeBlock class is in place, it needs to be called from within a ResetMemoryBasedBlockData() function of the CSystemModel class, which in turn is called at the end of the SignalPropagationDirect() function. Add a public member function to the CSystemModel class with the following prototype: void CSystemModel::ResetMemoryBasedBlockData(void). Edit the function as shown in the following to iterate through the block list and call the CBlock-derived ResetBlockData() function. Both the Derivative and Integrator blocks have internal memory that needs to be reset, and these blocks are explicitly identified.

```cpp
void CSystemModel::ResetMemoryBasedBlockData()
{
    CString blk_name; // block name
    list<CBlock*>::iterator it_blk; // block iterator
    // Reset block data of those blocks that have memory, i.e. remember
    // previous values
    for (it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
    {
        blk_name = (*it_blk)->GetBlockName();
        if ((blk_name == "derivative_block") || (blk_name == "integrator_block"))
        {
            (*it_blk)->ResetBlockData();
        }
    }
    return;
}
```

Finally, the ResetMemoryBasedBlockData() function needs to be called at the end of the SignalPropagationDirect() function, as shown in bold in the following (the rest of the function remains unchanged as denoted by the ellipsis "... ").

```cpp
void CSystemModel::SignalPropagationDirect()
{
    ...
    // -- Loop for n_TimeSteps + 1, from t_0 = 0, UP TO AND INCLUDING the
    // last time point t_n
    for(t_cnt = 0; t_cnt <= n_TimeSteps; t_cnt++)
    {
        ...
    }
    // -- RESET ALL BLOCKS THAT HAVE MEMORY, I.E. RETAIN PAST VALUES
    ResetMemoryBasedBlockData();
    // -- RESET ALL REF-FROM-PORTS OF CONNECTIONS EMANATING FROM BEND
    // POINTS BACK TO NULL
    ...
    return;
}
```

## 21.6.3.7 Testing the Derivative Block

A simple model involving direct signal propagation containing a Linear Function (Figure 21.10a) or a Signal Generator (Figure 21.10c) source block, connected to a Derivative and then an Output block, is shown in Figure 21.10. Either the three- or five-point derivative method may be selected using the block dialog parameter input window.

The Linear Function signal is defined as

![](img/6111abe16905abce988c6281cdf49178_600_0.png)
