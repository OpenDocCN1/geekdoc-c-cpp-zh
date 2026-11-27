
## 21 Block Operations

### 21.1 INTRODUCTION

Chapter 19 introduced the idea of signal propagation and block-based data operation using a `SignalPropagationDirect()` function in the CSystemModel class and a virtual `OperateOnData()` function in the CBlock class, respectively. The CConstantBlock and COutputBlock versions of `OperateOnData()` were shown to work in a simple example involving a Constant and an Output block connected by a single connection object containing CSignal data. Here, various overriding `OperateOnData()` functions are added, including any subsidiary functions to allow them to work, to some of the remaining CBlock-derived classes, in particular, CDerivativeBlock, CDivideBlock, CGainBlock, CIntegratorBlock, CLinearFnBlock, CSignalGeneratorBlock, and CSumBlock. The implementation of the data operation functions of the subsystem-related and Transfer function blocks will be postponed till later.

### 21.2 LINEAR FUNCTION BLOCK DATA OPERATION

The Linear Function block as pictured in Figure 21.1 is a Source block that, like the Signal Generator block, generates a scalar signal value at each time-step of the simulation. The dialog window input parameters for the Linear Function block are the initial and final times at which the signal is activated, $t_{i0}$ and $t_{f0}$ respectively, the initial value of the signal $f(t_{i0})$, and the derivative of the linear function, $f'(t)$, for $t \in [t_{i0}, t_{f0}]$. Figure 21.2a shows an example of Linear Function block parameters: $t_{i0} = 2.0s, t_{f0} = 8.0s, f(t_{i0}) = 0$, and $f'(t) = 1$, where the model simulation parameters are $t_s = 0.0s, t_f = 10.0s$, and $\Delta t = 1.0s$. Hence, at simulation time point $t = 2.0s$, the Linear Function will be activated and has a value $f(2) = 0.0$, then the value of $f(t)$ increases linearly up to time point $t = 8.0s$, and thereafter $f(t) = 6.0$ until the end of the simulation as shown by the generated numerical output in Figure 21.2b.

To generate a linear function-based signal, a block-based data operation function is required that converts dialog-based user input into a piecewise linear function. Hence, add a public virtual member function to the CLinearFnBlock class with the prototype: `virtual int CLinearFnBlock::OperateOnData(int t_cnt, double t, double delta_t)` Edit the function as shown to generate a scalar linear function value and to write it to its output connection's CSignal data member.

![](img/6111abe16905abce988c6281cdf49178_573_0.png)

FIGURE 21.1 Linear Function block connected to an Output block in direct signal propagation.

![](img/6111abe16905abce988c6281cdf49178_573_1.png)

FIGURE 21.2 Linear Function block. (a) Parameter input dialog window showing the parameters, t0 = 2.0s, tf = 8.0s, f(t0) = 0, and f'(t) = 1 (with model simulation parameters t0 = 0.0s, tf = 10.0s, and dt = 1.0s), and (b) corresponding graph.

```cpp
int CLinearFnBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
    int i;
    int nrows = 1;    // nrows of matrix Y
    int ncols = 1;    // ncols of matrix Y
    int valid = 0;    // (1) operational error,
                     // (0) read/write error, (1) no error
    double c;
    double m = m_dDerivative; // slope
    double t_init = m_dTimeInit;   // t_init
    double t_final = m_dTimeFinal; // t_final
    double y;
    double y_init = m_dValueInit;  // y(t_init)
    double **Y_matrix = NULL;      // Y matrix to hold y(t) output value

    // -- MEMORY NEW
    Y_matrix = new double *[nrows]; // allocate an array of ptrs-to-double
    for (i=0; i<nrows; i++)
    {
        Y_matrix[i] = new double [ncols]; // allocate an array of doubles
    }
    // -- EVALUATE LINEAR FN SIGNAL
    c = y_init - m*t_init; // y intercept "c" for the equ. of a line, y = mt + c
    if (t < m_dTimeInit) // before linear fn starts
    {
        y = y_init;
    }
    else if (t >= m_dTimeInit && (t <= m_dTimeFinal)) // during linear fn
    {
        y = m*t + c;
    }
    else if(t > m_dTimeFinal)    // after linear fn ends
    {
        y = m*t_final + c;
    }
    Y_matrix[0][0] = y;    // assign linear fn signal to matrix
    // WRITE DATA TO OUTPUT SIGNAL
    valid = WriteDataToOutputSignal(Y_matrix, nrows, ncols);
    // -- MEMORY DELETE
    for (i=0; i<nrows; i++)
    {
        delete [] Y_matrix[i];    // delete the row arrays
    }
    delete [] Y_matrix;    // delete the array (column vector) holding the row arrays
    // Return connection signal status
    return valid;
}
```

The OperateOnData() function of the CLinearFnBlock class simply generates a scalar linear function value for each time ("t_cnt") it is called. Initially, memory is allocated as a two-dimensional array, since a matrix data structure is used in the call to WriteDataToOutputSignal(). Then, based upon the value of the time variable t, before the initial time point of signal activation (t < t_{i0}), during the time domain of signal activation (t_{i0} \le t \le t_{f0}), or after the final time point of signal activation (t > t_{f0}), the correct value f(t) is generated and written to the output connection's CSignal data member.

### 21.3 SIGNAL GENERATOR BLOCK DATA OPERATION

The Signal Generator block shown in Figure 21.3 is a Source block that generates a scalar signal value at each time-step of the simulation corresponding to one of the functions: sine, random, or square. The dialog window input parameters for the Signal Generator block are function type f(t) (sine, random, or square), amplitude A, angular frequency $\omega = 2\pi/T$ (rad/s) (where T is the period), phase $\phi$ (rad), and the domain-based units, rad/s or Hz, as shown in Figure 21.4a. The sine and square waves are shown in Figure 21.4b; the random function simply generates a uniformly random number at each time-step.

![](img/6111abe16905abce988c6281cdf49178_574_0.png)

FIGURE 21.3 Simple model involving a Signal Generator and an Output block to test generated signals.

![](img/6111abe16905abce988c6281cdf49178_575_0.png)

![](img/6111abe16905abce988c6281cdf49178_575_1.png)

FIGURE 21.4 Signal Generator block. (a) Parameter input dialog window and (b) sine and square wave functions f(t) vs. t.

Add a public virtual member function to the CSignalGeneratorBlock class with the prototype: `virtual int CSignalGeneratorBlock::OperateOnData(int t_cnt, double t, double delta_t)`. Edit the function as shown in the following to generate one of three scalar function values per time-step and write it to its output connection's CSignal data member.

```cpp
int CSignalGeneratorBlock::OperateOnData( int t_cnt, double t,
double delta_t)
{
    int i;
    int nrows = 1;    // nrows of matrix Y
    int ncols = 1;    // ncols of matrix Y
    int valid = 0;    // (-1) operational error,
                      // (0) read/write error, (1) no error
    int random_no;    // integer random number generated
    static int rand_flag = 0; // random no. generator seed flag
    double uniformly_rand; // random number converted to the unit interval
    double A = m_dAmplitude; // amplitude
    double phase = m_dPhase; // phase angle (rad)
    double omega = m_dFrequency; // angular frequency (rad/s)
    double y;    // y(t)
    double **Y_matrix = NULL; // Y matrix to hold y(t) output value

    // -- MEMORY NEW
    Y_matrix = new double *[nrows]; // allocate an array of ptrs-to-double
    for(i=0; i<nrows; i++)
    {
        Y_matrix[i] = new double[ncols]; // allocate an array of doubles
    }

    // -- GENERATE SIGNAL.
    if(m_strFnType == "Random")      // uniformly random number [0,1]
    {
        if(rand_flag == 0)
        {
            srand((unsigned)time(NULL));   // seed the random number generator with time value to get truly random numbers
            rand_flag++;                   // seed once per simulation
        }
        random_no = rand();
        uniformly_rand = double(random_no)/double(RAND_MAX);
        y = uniformly_rand;
    }
    else if(m_strFnType == "Sine")   // sine wave
    {
        y = A*sin(omega*t + phase);
    }
    else if(m_strFnType == "Square") // square wave based on sine wave
    {
        y = A*sin(omega*t + phase);     // use the sin wave to generate the square wave
        if(y > 0)
        {
            y = 1;
        }
        else if(y == 0)
        {
            y = 0;
        }
        else if(y < 0)
        {
            y = -1;
        }
    }
    Y_matrix[0][0] = y;               // assign signal to matrix
    // WRITE DATA TO OUTPUT SIGNAL
    valid = WriteDataToOutputSignal(Y_matrix, nrows, ncols);
    // -- MEMORY DELETE
    for(i=0; i<nrows; i++)
    {
        delete [] Y_matrix[i];        // delete the row arrays
    }
    delete [] Y_matrix;               // delete the array (column vector) holding the row arrays
    // Return connection signal status
    return valid;
}
```

The OperateOnData() function for the Signal Generator block is separated into three conditional sections to generate the random, sine, or square wave form. The random number generator is
