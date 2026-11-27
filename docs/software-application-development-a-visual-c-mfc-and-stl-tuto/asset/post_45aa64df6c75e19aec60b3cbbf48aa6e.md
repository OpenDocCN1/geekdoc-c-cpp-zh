
That is, the formula for the derivative \( f'(t_1) \) at the current time point \( t_1 \) now involves two known quantities: the current and previous values of the functions, \( f(t_1) \) and \( f(t_0) \), respectively, or more generally,

```
\( f'(t) \approx \frac{f(t) - f(t-h)}{h} \) (21.6)
```

Hence, this form of the derivative should be used in place of the original three-point derivative (21.1) during the simulation for \( t \ge t_1 \).

## 21.6.2 Five-Point Derivative

The five-point derivative of a function, as presented in Ref. [1], is

```
\( f'(t) = \frac{(-f(t+2h) + 8f(t+h) - 8f(t-h) + f(t-2h))}{12h} \) (21.7)
```

However, as shown earlier, to compute this derivative, knowledge of two future values, \( f(t+h) \) and \( f(t+2h) \), is required. A linear extrapolation may again be used to transform the expression of the derivative to involve only known values at the current time point \( t \). Let \( t_2 = t \), this implies that \( t_0 = t - 2h \), \( t_1 = t - h \), \( t_3 = t + h \), and \( t_4 = t + 2h \). Hence, to determine \( f'(t_2) \), an estimation through extrapolation of \( f(t) \) is required to obtain \( f(t_3) = f(t+h) \) and \( f(t_4) = f(t+2h) \). Now, using the two-point form of the equation of a line (21.2),

```
\( f(t_3) = f(t_1) + \frac{f(t_2) - f(t_1)}{t_2 - t_1} (t_3 - t_1) \)
\( = 2f(t_2) - f(t_1) \)
(21.8)
```

and

```
\( f(t_4) = f(t_2) + \frac{f(t_3) - f(t_2)}{t_3 - t_2} (t_4 - t_2) \)
\( = 2f(t_3) - f(t_2) \)
(21.9)
```

Now, the five-point derivative (21.7) may be used to determine \( f'(t_2) \) as follows:

```
\( f'(t_2) = (-f(t_4) + 8f(t_3) - 8f(t_1) + f(t_0)) \frac{1}{12h} \) (21.10)
```

and on substitution of the expressions for \( f(t_3) \) and \( f(t_4) \) given by (21.8) and (21.9), respectively, one obtains

```
\( f'(t_2) = \frac{(13f(t_2) - 14f(t_1) + f(t_0))}{12h} \) (21.11)
```

That is, using extrapolation, the derivative \( f'(t) \) at the current time point involves known function values: \( f(t_2) \), \( f(t_1) \), and \( f(t_0) \) at the current and previous time points, or more generally,

```
\( f'(t) \approx \frac{(13f(t) - 14f(t-h) + f(t-2h))}{12h} \) (21.12)
```

Hence, this form of the derivative should be used in place of the five-point derivative (21.7) during the simulation for \( t \ge t_2 \).

## 21.6.3 IMPLEMENTING THE OperateOnData() FUNCTION

To implement the CDerivativeBlock::OperateOnData() function, the following additions are required:
- an OperateOnData() method
- a CalculateThreePointDerivative() function
- a CalculateFivePointDerivative() function
- class member variables
- a ResetBlockData() method
- a ResetMemoryBasedBlockData() function

### 21.6.3.1 Addition of an OperateOnData() Function

The OperateOnData() function for the CDerivativeBlock class calculates the numerical derivative of a function f(t) to yield f'(t) using either the three-point or five-point forms of the derivative. Add a public virtual member function to the CDerivativeBlock class with the prototype: virtual int CDerivativeBlock::OperateOnData(int t_cnt, double t, double delta_t). Edit the function as shown in the following, structuring the function to call either the three-point or five-point derivative functions and to write the derivative result to the output connection's CSignal data member.

```cpp
int CDerivativeBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
int i;
int j;
int ncols_in = 0; // ncols of input signal matrix
int nrows_in = 0; // nrows of input signal matrix
int nsignals = 0; // number of incoming signals
int valid = 0; // (-1) operational error,
(0) read/write error, (1) no error
double f_dot = 0; // f'(t), the derivative of f(t) at
current time t
double *f_at_t = NULL; // f(t), the input signal vector to
the block
double **matrix_in = NULL; // matrix data of input signals
CString sMsg; // string to be displayed
CString sMsgTemp; // temp msg.
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.
// GET INPUT SIGNAL DATA
valid = ReadDataFromSingleInputSignal(matrix_in, &nrows_in,
&ncols_in);
if (valid == 0)
{
return valid; // exit function since input invalid
}
else if (valid == 1)
{
valid = 0; // reset signal validity for output signal test
}
// CHECK IF INPUT SIGNAL IS NOT A SCALAR, ROW OR COLUMN VECTOR
if ((nrows_in > 1) && (ncols_in > 1))
{
sMsgTemp.Format("\n CDerivativeBlock::OperateOnData()\n");
sMsg = sMsgTemp;
sMsgTemp.Format( "\n WARNING: error in computing the numerical
derivative.\n" );
sMsg+=sMsgTemp;
sMsgTemp.Format( " Invalid input signal\n" );
sMsg+=sMsgTemp;
sMsgTemp.Format( " That is: signal = f(t), or signal = [f1(t),
f2(t), ..., fm(t)].\n" );
sMsg+=sMsgTemp;
AfxMessageBox( sMsg, nType, nIDhelp ); // msg. box
valid = -1; // valid = -1 implies dimensionality error
return valid; // Exit function since input not a
scalar fn of a scalar var, or a vector of scalar fns of
scalar vars.
}
else
{
m_iNrows = nrows_in; // record the no. of rows for memory
deletion
}
// SET TIME COUNT REF AND NO. OF TIMES THE FN IS CALLED AT THIS TIME
POINT
if( m_i_t_cnt_ref == t_cnt )
{
m_iNCallsPerTimeCnt++; // no. of calls per time-based iteration
(t_cnt)
}
else
{
m_i_t_cnt_ref = t_cnt;
m_iNCallsPerTimeCnt = 1;
}
// WRITE DATA TO OUTPUT SIGNAL IF ALREADY DETERMINED ON A PREVIOUS CALL
if( m_iNCallsPerTimeCnt > 1 )
{
valid = WriteDataToOutputSignal( m_dMatrixOut, nrows_in, ncols_in );
return valid;
}
// GET THE NUMBER OF INCOMING SIGNALS
if( (nrows_in >= 1) && (ncols_in == 1) )
{
nsignals = nrows_in;
}
else if( (nrows_in == 1) && (ncols_in >= 1) )
{
nsignals = ncols_in;
}
// MEMORY ALLOC UPON EACH CALL TO THE FN
f_at_t = new double[nsignals]; // memory alloc for double *f_at_t,
i.e., f(t).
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
// ASSIGN INPUT SIGNAL MATRIX DATA TO f(t) VECTOR
if(nrows_in >= ncols_in)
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
    // Set f(t-h) FOR THE NEXT ITERATION to be f(t) OF THE CURRENT ITERATION
    for(i=0; i<nsignals; i++)
    {
        m_f_at_t_minus_h[i] = f_at_t[i];
    }
}
else if((m_iDerivativeMethod == 0) && (t_cnt >= 1)) // At time
t_cnt >= 1
{
    for(i=0; i<nsignals; i++)
    {
        // Calculate 3-pt derivative using f(t), f(t-h) and delta_t
        f_dot = CalculateThreePointDerivative(m_f_at_t_minus_h[i],
                                              f_at_t[i], delta_t);
        // Assign f_dot = f'(t) to the output signal
        if(nrows_in >= ncols_in)
        {
            m_dMatrixOut[i][0] = f_dot;
        }
        else if(ncols_in >= nrows_in)
        {
            m_dMatrixOut[0][i] = f_dot;
        }

        // Set f(t-h) FOR THE NEXT ITERATION to be f(t) OF THE CURRENT
        // ITERATION
        m_f_at_t_minus_h[i] = f_at_t[i];
    }
}
// -- FIVE(5)-POINT DERIVATIVE
if ((m_iDerivativeMethod == 1) && (t_cnt < 2)) // At less than
    2 calls to the fn
{
    // No derivative can be determined
    for(i=0; i<nrows_in; i++)
    {
        for(j=0; j<ncols_in; j++)
        {
            m_dMatrixOut[i][j] = 0.0;
        }
    }

    // SET UP PREVIOUS VALUES f(t-2h) for t_cnt = 0, and f(t-h) for
    // t_cnt = 1
    if(t_cnt == 0)
    {
        for(i=0; i<nsignals; i++) // For each incoming signal
        {   stored in each row of signal_vec
            m_f_at_t_minus_2h[i] = f_at_t[i]; // Set f(t-2h) FOR THE
            NEXT ITERATION to be f(t) OF THE CURRENT ITERATION
        }
    }
    else if(t_cnt == 1)
    {
        for(i=0; i<nsignals; i++) // For each incoming signal
        {   stored in each row of signal_vec
            m_f_at_t_minus_h[i] = f_at_t[i]; // Set f(t-h) FOR THE
            NEXT ITERATION to be f(t) OF THE CURRENT ITERATION
        }
    }
}
```
