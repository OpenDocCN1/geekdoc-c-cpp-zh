```
// MEMORY ALLOC OF VARS ONLY WHEN t = 0
if(t_cnt == 0)
{
    m_f_at_t_minus_h = new double[nsignals]; // memory alloc for
    double *m_f_at_t_minus_h member var (array): f(t-h).
    m_f_at_t_minus_2h = new double[nsignals]; // memory alloc for
    double *m_f_at_t_minus_2h member var (array): f(t-2h).
    m_dMatrixOut = new double *[nrows_in]; // allocate an array
    of ptrs-to-double
    for(i=0; i<nrows_in; i++)
    {
        m_dMatrixOut[i] = new double[ncols_in]; // allocate an array
        of doubles
    }
}
```

```
// ASSIGN INPUT SIGNAL MATRIX DATA TO f(t) VECTOR
if(nrows_in >> ncols_in)
{
    for(i=0; i<nsignals; i++)
    {
        f_at_t[i] = matrix_in[i][0]; // f(t) is current incoming
        signal at time t
    }
}
else if(ncols_in >= nrows_in)
{
    for(i=0; i<nsignals; i++)
    {
        f_at_t[i] = matrix_in[0][i]; // f(t) is current incoming
        signal at time t
    }
}
```

```
// -- THREE (3) -POINT DERIVATIVE
if((m_iDerivativeMethod == 0) && (t_cnt == 0)) // At time t_cnt = 0
{
    // No derivative can be determined
    for(i=0; i<nrows_in; i++)
    {
        for(j=0; j<ncols_in; j++)
        {
            m_dMatrixOut[i][j] = 0.0;
        }
    }
}
// FOR EACH INCOMING SIGNAL STORED IN EACH ROW OF signal_vec
for(i=0; i<nsignals; i++)
{
    m_f_at_t_minus_h[i] = f_at_t[i]; // Set f(t-h) FOR THE
    NEXT ITERATION to be f(t) OF THE CURRENT ITERATION
}
else if((m_iDerivativeMethod == 0) && (t_cnt >= 1)) // At time
t_cnt >= 1
{
// FOR EACH INCOMING SIGNAL STORED IN EACH ROW OF signal_vec
```