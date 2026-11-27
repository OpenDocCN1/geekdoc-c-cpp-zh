
```
nr_status = -2;
nrerror("Singular matrix in routine ludcmp().", nr_status);
if (vv != NULL)
{
    delete [] vv;
    vv = NULL;
}
return nr_status;
}
vv[1] = 1.0;big;
end for i
// end for j
// Memory delete
if (vv != NULL)
{
    delete [] vv;
    vv = NULL;
}
// DiagramEng-altered
return nr_status;
}
```

### 23.4.4.4 Modify newt()

The last function that calls nrerror() as a result of numerical problems is newt().

- 1. Modify the newt() function prototype in the "NewtonMethod.h" header file as follows:
   int CNewtonMethod::newt(double *x, int n, int *check).
- 2. Edit the newt() function, as shown in bold in the following, to return the value of
   "nr_status": nrerror() is called if "nr_status" is equal to "-2".

```cpp
int CNewtonMethod::newt(double *x, int n, int *check)
{
    int i;
    ...
    int nr_status = 1; // value indicating the nr method status:
    // -2 (numerical error), -1 (memory allocation error), 1 (no error)
    ...
    if (test < 0.01*TOLF)
    {
        *check = 0;
        memory_delete_newt(idx, g, p, xold, fjac, n);
        return nr_status;
    }
    ...
    // Start of iteration loop
    for (its = 0; its < MAXITS; its++)
    {
    fdjac(n, x, fvec, fjac, vecfunc);
    fdjac(n, x, fvec, fjac);
// -- DiagramEng-altered test of fjac
nr_status = CheckJacobian(fjac, n, n);
if(nr_status == -2)
{
    nrerror("Numerical problem concerning fjac() detected in newt().", nr_status);
    memory_delete_newt(idx, g, p, xold, fjac, n);
    return nr_status;
}

// -- DiagramEng-altered
nr_status = ludcmp(fjac, n, idx, &d); // solve linear equs by
LU decomp
if(nr_status == -2)
{
    nrerror("Numerical problem concerning ludcmp() detected in newt().", nr_status);
    memory_delete_newt(idx, g, p, xold, fjac, n);
    return nr_status;
}

lubksb(fjac, n, idx, p);

// -- DiagramEng-altered
nr_status = lnsrch(n, xold, xold, fold, g, p, x, &f, stpmax, check);
if(nr_status == -2)
{
    nrerror("Numerical problem concerning lnsrch() detected in newt().", nr_status);
    memory_delete_newt(idx, g, p, xold, fjac, n);
    return nr_status;
}

if(test < TOLF)
{
    *check = 0;
    memory_delete_newt(idx, g, p, xold, fjac, n);
    return nr_status;
}

// Check for gradient of f zero, i.e. spurious cgce.
if(*check)
{
    *check = (test < TOLMIN ? 1 : 0);
    memory_delete_newt(idx, g, p, xold, fjac, n);
    return nr_status;
}

if(test < TOLX)
{
    memory_delete_newt(idx, g, p, xold, fjac, n);
    return nr_status;
}

// end "for its"

// DiagramEng-altered
nr_status = -2;
nrerror("MAXITS exceeded in newt().", nr_status);
memory_delete_newt(idx, g, p, xold, fjac, n);
return nr_status;
}
```

The reader will have noticed a call to the diagnostic function CheckJacobian() (mentioned in Section 23.4.2); this is used to check whether the Jacobian matrix, "fjac", is singular, i.e., whether it contains a row of zeros. This test is actually made at the start of ludcmp() and is used in newt() to detect problems of a little earlier.

- 1. Hence, edit the new public member function CheckJacobian() of the CNewtonMethod class, as shown in the following.

- 2. Also add a new public member function to the CNewtonMethod class to print the Jacobian matrix, with the prototype int CNewtonMethod::PrintMatrix(double **M, int nrows, int ncols), and edit it as shown in the following.

```cpp
int CNewtonMethod::CheckJacobian(double **fjac, int nrows, int ncols)
{
    int i;
    int j;
    int nr_status = 1; // nr method status: -2 (numerical error),
                     // -1 (memory allocation error), 1 (no error)
    double big;
    double temp;

    // Check for zero row i.e. a singular Jacobian matrix
    for(i=0; i<nrows; i++)
    {
        big = 0.0;
        for(j=0; j<ncols; j++)
        {
            if((temp = fabs(fjac[i][j])) > big)
            {
                big = temp;
            }
        }
        if(big == 0.0)
        {
            PrintMatrix(fjac,nrows,ncols);
            nr_status = -2;
            nrerror("CheckJacobian(): Jacobian fjac is singular.",
                    nr_status);
            break; // break from for loop since zero row is found
        }
    }
    return nr_status;
}
```

```cpp
int CNewtonMethod::PrintMatrix(double **M, int nrows, int ncols)
{
    int i;
    int j;
    CString sMsg; // main msg string
    CString sMsgTemp; // temp msg string
    UINT nType = MB_OK; // style of msg_box
    UINT nIDhelp = 0; // help context ID for the msg.
    // If the matrix is NULL then return.
    if (M == NULL)
    {
        return 1;
    }
    sMsgTemp.Format("\n PrintMatrix()\n");
    sMsg += sMsgTemp;
    // Print Matrix
    sMsgTemp.Format("\n");
    sMsg += sMsgTemp;
    for(i=0; i<nrows; i++)
    {
        for(j=0; j<ncols; j++)
        {
            //sMsgTemp.Format("%-10.3e", M[i][j]); // left adjusted,
            // total width 10, 3 decimal places, exponential notation
            sMsgTemp.Format("%lf", M[i][j]); // standard double
            sMsg += sMsgTemp;
        }
        sMsgTemp.Format("\n");
        sMsg += sMsgTemp;
    }
    sMsgTemp.Format("\n");
    sMsg += sMsgTemp;
    // Display msg_box
    AfxMessageBox(sMsg, nType, nIDhelp);
    return 0;
}
```

These changes to the CNewtonMethod functions allow for better error checking and a more informative termination of computation.

### 23.4.4.5 Modify All nrerror() Calls Concerning Memory Allocation Failure

Now all the functions (of the CNewtonMethod class) that call nrerror() (due to a memory allocation failure, as listed in the left column of Table 23.3.1c, memory_dmatrix(), memory_dvector(), and memory_ivector(), need to be modified to pass the "nr_status" value equal to "-1", indicating that the program should exit to the system. All of these calls are of the same form, i.e., nrerror("string message", nr_status), equivalently, nrerror("string message", -1). For example, the function, memory_dvector(), is modified as shown in bold in the following; the other functions may be augmented in a similar manner.

```cpp
double* CNewtonMethod::memory_dvector(int n)
{
    double *v = NULL;
    // Memory Alloc
    v = new double[n];
    // Check memory
    if (!v)
    {
        //nrerror("memory_dvector(), memory allocation failure.");
        nrerror("memory_dvector(), memory allocation failure.", -1);
    }
    return v;
}
```

### 23.4.4.6 Modify Relevant Functions to Process the Integer Returned from newt()

Now the returned “nr_status” integer from newt() needs to be passed back to the SignalPropagationSystemOfEquations() function via the NewtonSolver() function. Hence, perform the following alterations.

- 1. Assign the result of the call to newt() to the variable, “valid”, in NewtonSolver(), as shown in the following; if the newt() function evaluates successfully, then “nr_status” will be “1” and so too the variable “valid”.

```cpp
int CSystemModel::NewtonSolver(int nrows, double *x_vec, int t_cnt,
                               double t, double delta_t)
{
    int i;
    int check;
    int valid = 1;
    ...
    valid = probObj.newt(x, nrows, &check);
    if(valid == 1) // if valid == 1 then newt() is in error
    {
        valid = 0;
        probObj.PrintVector(x, nrows);
    }
    // Prepare the solution vector x_vec from the vector x returned by
    // newt() if newt() not in error.
    if(valid == 1)
    {
        for(i=0; i<nrows; i++)
        {
            x_vec[i] = x[i];
        }
    }
    // MEMORY DELETE
    if(x != NULL)
    {
        delete [] x;
        x = NULL;
    }
    return valid;
}
```

- 2. Modify the SignalPropagationSystemOfEquations() function to process the integer value returned from newt() as shown in bold in the following.

```cpp
void CSystemModel::SignalPropagationSystemOfEquations()
{
    ...
// -- Loop for n_TimeSteps + 1, from t_0 = 0, UP TO AND INCLUDING the
// last time point t_n
for(t_cnt = 0; t_cnt < n_TimeSteps; t_cnt++)
{
    ...
    // PERFORM NEWTON ITERATION TO DETERMINE THE VECTOR x_vec,
    // i.e. x, THAT SATISFIES F(x) = x - f(x) = 0
    valid = NewtonSolver(nrows, x_vec, t_cnt, t, delta_t);

    // If the NewtonSolver() function is in error, print a msg. and
    // break from the time-based loop.
    if(valid == 0)
    {
        sMsg.Format("");
        sMsgTemp.Format("\n SignalPropagationSystemOfEquations() \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n WARNING! Unsuccessful NewtonSolver()");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n operation\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("Check all numerical values before restarting the simulation!\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n Aborting simulation!\n");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
        break; // break from "for t_cnt"
    }
    ...
}
...
return;
```

Now if the user experiences a memory allocation problem or a numerical problem in the newt()-based code, the code will either exit to the system (nr_status = -1) or abort the simulation (nr_status = -2), respectively. The user can experiment with numerical error detection by constructing a simple linear system with a feedback loop, as shown in Figure 23.1, and set the source function, \(f_\theta(t) = 1\) (e.g. using a Linear Function block with \(f_\theta(0) = t\), where \(f(t) = 0\)), and the gain constant, \(k_2 = 1\), to make the system singular, i.e., the leading matrix of the system, \(Ax = b\), is singular (as discussed in Chapter 19). The error reported reads as follows: “Numerical Recipes run-time error ... Roundoff problem in lnsrch().” This is followed by error messages from functions higher up the hierarchy, i.e., in newt() and SignalPropagationSystemOfEquations().

## 23.4.5 ADDITION OF THE MANUAL ASSERTION FUNCTIONS TO THE PROJECT

The Win32 Console Application project involving the source and header files “Newton.cpp/h” introduced manual implementations of the equivalent system-provided assert() function,

![](img/6111abe16905abce988c6281cdf49178_744_0.png)

FIGURE 23.1 Simple linear system with a feedback loop that is singular if \(f_\theta(0) = 1\) and \(k_2 = 1\).
