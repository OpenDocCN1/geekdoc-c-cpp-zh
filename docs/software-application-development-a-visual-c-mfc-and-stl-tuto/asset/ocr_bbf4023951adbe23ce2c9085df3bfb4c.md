CIntegratorBlock::ResetBlockData(void), and edit it as shown in the following to deallocate memory and reset member variables.

```
void CIntegratorBlock::ResetBlockData(void)
{
    int i;

    // Reinitialize member vars
    m_nCallsPerTimeCnt = 0;    // no. of times the fn is called per
    t_cnt (time point)
    m_i_t_cnt_ref = 0;    // ref time cnt

    // MEMORY DELETE
    if (m_dMatrixOut != NULL)
    {
        for (i=0; i<m_nRowsOut; i++)
        {
            delete [] m_dMatrixOut[i];    // delete the row arrays
        }
        delete [] m_dMatrixOut;    // delete the array
        // (column vector) holding the row arrays
        m_dMatrixOut = NULL;
    }

    if (m_y_at_t_minus_h != NULL)
    {
        delete [] m_y_at_t_minus_h;    // delete member var array
        // f(t-h) holding all signal's f (t-h) values
        m_y_at_t_minus_h = NULL;
    }
    if (m_y_dot_at_t_minus_h != NULL)
    {
        delete [] m_y_dot_at_t_minus_h;    // delete member var array
        // f(t-2h) holding all signal's f (t-2h) values
        m_y_dot_at_t_minus_h = NULL;
    }
}
```

The CIntegratorBlock::ResetBlockData() function may be called from the CIntegratorBlock::~CIntegratorBlock() destructor function in a similar manner to that shown for the CDerivativeBlock, as follows. In addition, it is called from ResetMemoryBasedBlockData() of the CSystemModel class, shown earlier.

```
CIntegratorBlock::~CIntegratorBlock(void)
{
    // Delete the initial condition vector whose memory was allocated in
    // ConvertStringToDoubleVector()
    if (m_dICVector != NULL)
    {
        delete [] m_dICVector;
        m_dICVector = NULL;
    }

    // Reset block data
    ResetBlockData();    // reset: m_y_at_t_minus_h, m_y_dot_at_t_minus_h,
    m_dMatrixOut
}
```