

![](img/6111abe16905abce988c6281cdf49178_606_0.png)

**图 21.11** 涉及线性函数、积分器和输出模块的线性函数直接积分（无反馈回路）的简单模型。

from the Linear Function block, which subsequently enters the Integrator block, for this example, is \(f(t) = t\) and forms the right-hand side of the scalar state equation

```
\(\dot{y} = f(t, y)\) (21.32)
```

(Vector systems may be constructed by multiplying scalar functions by the appropriate unit vector and summing them to form a first-order state vector (21.17).)

The scalar form of Euler's method

```
\(y_{n+1} = y_n + hf(t_n, y_n)\) (21.33a)
```

or equivalently

```
\(y_n = y_{n-1} + hf(t_{n-1}, y_{n-1})\) (21.33b)
```

can be used to obtain approximate state values \(y_n\) where the corresponding exact values are \(y(t_n) = t_n^2/2\), for \(n = 0, 1, ..., N\), where \(N\) is the final time point of the simulation. Table 21.1 shows

| n | \(t_n\) | \(y_n = y_{n-1} + hf(t_{n-1}, y_{n-1})\) | \(y(t_n) = \frac{t_n^2}{2}\) | \(e_n = y(t_n) - y_n\) |
|---|---|---|---|---|
| 0 | 0 | \(y_0 = 0\) | \(y(0) = 0\) | 0 |
| 1 | 0.1 | \(y_1 = 0\) | \(y(0.1) = 0.005\) | 0.005 |
| 2 | 0.2 | \(y_2 = 0.01\) | \(y(0.2) = 0.02\) | 0.01 |
| 3 | 0.3 | \(y_3 = 0.03\) | \(y(0.3) = 0.045\) | 0.015 |
| 4 | 0.4 | \(y_4 = 0.06\) | \(y(0.4) = 0.08\) | 0.02 |
| 5 | 0.5 | \(y_5 = 0.10\) | \(y(0.5) = 0.125\) | 0.025 |
| ... | ... | ... | ... | ... |
| 20 | 2.0 | \(y_{20} = 1.9\) | \(y(2.0) = 2.0\) | 0.10 |

\(y_n\) are the approximate values at iteration n, where \(n \in [0:20]\); \(y(t_n)\) are the corresponding exact values; \(e_n = y(t_n) - y_n\) are the global truncation error values; \(y_n = y(0) = 0\); \(h = 0.1\) s.

![](img/6111abe16905abce988c6281cdf49178_607_0.png)

**图 21.12** 线性函数 $f(t) = t$ 及其精确 $y(t_n)$ 和数值 $y_n$ 积分，显示全局截断误差 $e_n$ 随时间增加。

the results of the numerical integration: the iteration number $n \in [0, N]$, $t_n$ is the time point that advances in constant time-steps $h = \Delta t = t_n - t_{n-1}$, and $e_n = y(t_n) - y_n$ is the global truncation error.

Figure 21.12 shows the graphs of the functions $y = f(t)$, $y = t$, the approximate numerical integral values $y_n$, and the exact values $y(t_n)$ vs. time for $t \in [0, 2.0]$ with $h = 0.1$s, where the data correspond to that in the preceding table. The function $f(t)$, $y$ is linear, hence the integral is quadratic, and the global truncation error increases with time. For this example, after 20 iterations, $e_{20} = h$.

## 21.7.5 实现 OperateOnData() 函数

To implement the OperateOnData() function for the CIntegratorBlock class, the following additions are required:

- OperateOnData() 方法
- EulerMethod() 函数
- GetIntegrationMethod() 函数
- 类成员变量
- ResetBlockData() 方法

The OperateOnData() function for the Integrator block performs the numerical integration of the incoming signal $y = f(t)$, $t$ to yield the numerical state vector $y(t)$. Add a public virtual member function to the CIntegratorBlock class with the prototype: virtual int CIntegratorBlock::OperateOnData(int t_cnt, double t, double delta_t). Edit the function as shown in the following to call the Euler integration method and to write the integral result to the output connection's CSignal data member.

```
int CIntegratorBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
    int i;
    int length_Y;    // length of y vector
    int ncols;       // no. of cols of matrix_in
    int nrows;       // no. of rows of matrix_in
    int valid = 0;                             // (-1) operational error, (0) read/write error, (1) no error
    double *y_at_t = NULL;                     // y_i = y_i-1 + h*f(t_i-1, y_i-1)
    double **matrix_in = NULL;                 // input signal
    CString sIntegrationMethod;                // integration method
    CString sMsg;                              // string to be displayed
    CString sMsgTemp;                          // temp msg.
    UINT nType = MB_OK;                        // style of msg. box
    UINT nIDhelp = 0;                          // help context ID for the msg.

    // -- GET SYS MODEL VAR
    sIntegrationMethod = GetParentSystemModel()->GetIntegrationMethod();
    // get integration method from CSystemModel

    // Inform user of default integration method
    if(t_cnt == 0)
    {
        if(sIntegrationMethod == "Runge-Kutta (4th Order)")
        {
            sMsgTemp.Format("\\n CIntegratorBlock::OperateOnData( \\n");
            sMsg += sMsgTemp;
            sMsgTemp.Format("\\n No Runge-Kutta method specified as yet: defaulting to Euler method. \\n");
            sMsg += sMsgTemp;
            AfxMessageBox(sMsg, nType, nIDhelp);
        }
    }

    // -- GET INPUT SIGNAL DATA
    valid = ReadDataFromSingleInputSignal(matrix_in, &nrows, &ncols);
    if(valid == 0)
    {
        return valid;          // Exit function since input invalid
    }
    else if(valid == 1)
    {
        valid = 0;
    }

    // -- CHECK SIZE OF MATRIX_IN
    if((nrows > 1) && (ncols > 1))
    {
        sMsgTemp.Format("\\n CIntegratorBlock::OperateOnData( \\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\\n Input signal is not a row or column vector, but a matrix. \\");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\\n Aborting integration operation.");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDhelp);   // msg. box
        valid = -1;          // dimensionality error
        return valid;
    }

    // -- DETERMINE CONSISTENCY OF LENGTHS OF Y AND Y_INIT_COND
    if(nrows >= ncols)
    {
        length_Y = nrows;
    }
    else
    {
        length_Y = ncols;
    }

    // If incoming signal length not equal to length of init. cond. member variable vec, m_dICVector
    if(length_Y != m_iLength)
    {
        sMsgTemp.Format("\\nCIntegratorBlock::OperateOnData(\\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("* Input signal is not of same dimension as initial condition vector.");
        sMsg += sMsgTemp;
        sMsgTemp.Format("* Aborting integration operation.");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDhelp); // msg. box
        valid = -1; // dimensionality error
        return valid;
    }
    else
    {
        m_iNrowsOut = nrows; // assign the no. of rows of the output matrix signal for memory deletion purposes
    }

    // SET TIME COUNT REF AND NO. OF TIMES THE FN IS CALLED AT THIS TIME POINT
    if(m_i_t_cnt_ref == t_cnt)
    {
        m_iNCallsPerTimeCnt++;
    }
    else
    {
        m_i_t_cnt_ref = t_cnt;
        m_iNCallsPerTimeCnt = 1;
    }

    // WRITE DATA TO OUTPUT SIGNAL IF ALREADY DETERMINED ON A PREVIOUS CALL
    if(m_iNCallsPerTimeCnt > 1)
    {
        valid = WriteDataToOutputSignal(m_dMatrixOut, nrows, ncols);
        return valid;
    }

    // -- MEMORY NEW
    y_at_t = new double[length_Y];
    if(t_cnt == 0) // allocate memory for y_vec only at t_0
    {
        m_y_at_t_minus_h = new double[length_Y];
        m_y_dot_at_t_minus_h = new double[length_Y]; // allocate an array of doubles
    }

    m_dMatrixOut = new double *[nrows]; // allocate an array of ptrs-to-double to be same size as matrix_in
    for(i = 0; i < nrows; i++)
    {
        m_dMatrixOut[i] = new double[ncols]; // allocate an array of doubles
    }

    // -- ASSIGN IC VECTOR TO Y VECTOR INITIALLY (at t = 0)
    if(t_cnt == 0)
    {
        for(i = 0; i < length_Y; i++)
        {
            y_at_t[i] = m_dICVector[i]; // y_0 = y_init_cond = m_dICVector
        }
    }

    // -- PERFORM EULER INTEGRATION
    // y_i+1 = y_i + delta_t*y_dot(t_i, y_i), and hence y must be static
    // since it holds y_at_t_i and is updated to y_at_t_i+1, which
    // then becomes y_at_t_i upon the next entry into the OperateOnData()
    // fn, i.e. it must be "remembered" or remain persistent/static for the next iteration's evaluation. The vector y_dot is the incoming signal.
    if(t_cnt > 0)
    {
        // -- PERFORM CHOSEN NUMERICAL INTEGRATION
        if(sIntegrationMethod == "Euler (1st Order)")
        {
            EulerMethod(y_at_t, m_y_at_t_minus_h, m_y_dot_at_t_minus_h, delta_t, length_Y);
        }
        else if(sIntegrationMethod == "Runge-Kutta (4th Order)")
        {
            // Default Euler method used in absence of Runge-Kutta method.
            EulerMethod(y_at_t, m_y_at_t_minus_h, m_y_dot_at_t_minus_h, delta_t, length_Y);
        }
    }

    //sMsgTemp.Format("\n cIntegratorBlock::OperateOnData() \n");
    //sMsg += sMsgTemp;
    //sMsgTemp.Format("* length_y = %d, y_at_t[0] = %f, m_y_at_t_minus_h[0] = %f, m_y_dot_at_t_minus_h[0] = %f\n", length_Y, y_at_t[0], m_y_at_t_minus_h[0], m_y_dot_at_t_minus_h[0]);
    //sMsg += sMsgTemp;
    //AfxMessageBox(sMsg, nType, nIDhelp); // msg. box

    // -- ASSIGN MATRIX IN TO Y_DOT: the incoming signal is y_dot = f(t,y).
    if(nrows >= ncols)
    {
        for(i = 0; i < length_Y; i++)
        {
            m_y_dot_at_t_minus_h[i] = matrix_in[i][0];
        }
    }
}

