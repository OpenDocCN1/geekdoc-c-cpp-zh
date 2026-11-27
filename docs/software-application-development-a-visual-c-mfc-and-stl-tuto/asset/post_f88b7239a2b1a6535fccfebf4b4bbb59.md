
```
{
public:
// Constr/Destr
CNewtonMethod();
CNewtonMethod(int t_cnt, double t, double delta_t);
virtual ~CNewtonMethod();

// Newton Method related fns
//void fdjac(int n, float x[], float fvec[], float **df, void
(*vecfunc)(int n, float [], float []));
void fdjac(int n, double *x, double *fvec, double **df);
void fmin(double *x, int n);
void funcv(int n, double **x, double *f);
//void lnrsch(int n, float xold[], float fold[], float g[], float
p[], float x[], float *f, float stpmax, int *check, float
(*func)(int [], int n));
void lnrsch(int n, double *xold, double fold, double *g, double
*p, double *x, double *f, double stpmax, int *check,
void (*ludcmp)(double **a, int n, int *indx, double *b));
void ludcmp(double **a, int n, int *indx, double *d);
void** memory_dmatrix(int nrows, int ncols);
void memory_deletex(int *indx, double **g, double **p, double
*xold, double **fjac, int nrows);
double* memory_dvector(int n);
int memory_ivector(int n);
//void newt(float x[], int n, int *check, void(*vecfunc)
(int, float[], float[]));
void newt(double *x, int n, int *check);
//void (CNewMethod::*nrfunvc)(int n, float v[], float f[]);
void nrerror(char *error_text);

// Checking fns
int CheckJacobian(double **fjac, int nrows, int ncols);

// Printing fns
int PrintVector(double *v, int ncols);

private:
int m_t_cnt; // time count
double m_t; // time value
double m_delta_t; // time step size delta_t
double *fvec;
};
#endif // !defined(AFX_CNEWTONMETHOD_H__DC19AFC4_3263_4690_8914_B7F21D652DBD__INCLUDED_)
```

## 23.4.3 ADDITION OF THE CNewtonMethod CLASS MEMBER FUNCTION DEFINITIONS

The “NewtonMethod.h” header file contains the declarations of the functions of the CNewtonMethod class, some of which are unchanged from the object-oriented implementation (shown earlier), i.e., fdjac(), fmin(), lnrsch(), ludcmp(), newt(), the memory management functions, and the destructor, ~CNewtonMethod(). The function funcv() that provides F(x(t)) given x(t) is different, the three-argument construction function is new, and PrintVector() is modified.

- 1. Add (by copying and pasting) the implementations of the functions fdjac(), fmin(), lnsrch(), lubksb(), ludcmp(), newt(), the memory management functions, and the destructor, as shown earlier in "Newton.cpp" of the Win32 Console Application project, to the "NewtonMethod.cpp" source file of the Diagram Engine project.

- 2. Include the "assert.h" header file at the top of the "NewtonMethod.cpp" source file, since the system-provided assert() function is introduced for the newt()-related source code for diagnostic purposes; the manual implementations of the assertions are introduced later.

- 3. Edit the new construction function as shown in the following to initialize the member variables "m_t_cnt", "m_t", "m_delta_t", and "fvec".

```cpp
CNewtonMethod::CNewtonMethod(int t_cnt, double t, double delta_t)
{
    // Init time-based parameters
    m_t_cnt = t_cnt;
    m_t = t;
    m_delta_t = delta_t;

    // Init the fvec that is "communicated" by the fns within the class.
    fvec = NULL;
}
```

- 4. The CNewtonMethod::funcv(int n, double *x, double *f) function is called directly from fmin() and fdjac() as indicated by the function call tree shown in Table 23.1. Add the definition of the CNewtonMethod::funcv() function as shown in the following to the project, to return F(x(t)) given x(t) where the corresponding variables, "f" and "x", are used, respectively.

```cpp
void CNewtonMethod::funcv(int n, double *x, double *f)
{
    int i;

    int valid;
    double *f_vec = NULL; // vector that receives F(x)
    double *f_vec = NULL; // vector that receives f(x)
    double *x_vec = NULL; // vector that receives x of F(x) = x - f(x),
    // when working with CSystemModel fns.

    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.
    CDiagramEngDoc *pDoc = GetDocumentGlobal();

    // MEMORY ALLOC
    f_vec = memory_dvector(n); // f_vec = F(x) = x - f(x) in the
    // CSystemModel centric code, size = nrows
    f_vec = memory_dvector(n); // f_vec = f(x), of F(x) = x - f(x),
    // in the CSystemModel centric code, size = nrows
    x_vec = memory_dvector(n); // x_vec = x of F(x) = x - f(x),
    // in the CSystemModel centric code, size = nrows

    // Assign incoming x vector of the CNewtonMethod centric code, to
    // x_vec of the CSystemModel centric code.
    for(i=0; i<n; i++)
    {
        x_vec[i] = x[i];
    }
    // DETERMINE SYSTEM EQUATION VECTOR f_vec (f(x) of CSystemModel
    // centric code)
    // Retrieve the functional operation values, given the initial output
    // signal vector used by the block OperateOnData() fns.
    // f_vec = f(x) = [ f0(x), f1(x), ... fs-1(x)], where s = no. of blocks
    // that generate output signals.
    valid = pDoc->GetSystemModel()->DetermineSystemEquationsFunctionOperationVector(m_t_cnt, m_t, m_delta_t, x_vec, f_vec);
    if (valid == 0)
    {
        sMsgTemp.Format("\n CNewtonMethod::funcv()\n");
        sMsg+=sMsgTemp;
        sMsgTemp.Format("\n WARNING! Unsuccessful determination of f(x) \n");
        sMsg+=sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
    // BUILD F(x) = x - f(x) (= 0)
    for (i=0; i<n; i++)
    {
        F_vec[i] = x_vec[i] - f_vec[i];
    }
    // CONVERT F(x) of the CSystemModel centric code, to f(x) of the
    // CNewtonSolver centric code
    for (i=0; i<n; i++)
    {
        f[i] = F_vec[i];
    }
    // Print vectors to check values
    /*sMsgTemp.Format("\n Printing x_vec \n");
    sMsg+=sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp);
    PrintVector(x_vec, n);
    sMsgTemp.Format("\n Printing f_vec \n");
    sMsg+=sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp);
    PrintVector(f_vec, n);
    sMsgTemp.Format("\n Printing F_vec \n");
    sMsg+=sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp);
    PrintVector(F_vec, n);
    */
    // MEMORY DELETE
    if (F_vec != NULL)
    {
        delete [] F_vec;
        F_vec = NULL;
    }
    if (f_vec != NULL)
    {
        delete [] f_vec;
        f_vec = NULL;
    }
    if (x_vec != NULL)
    {
        delete [] x_vec;
        x_vec = NULL;
    }
}
```

Initially memory is allocated, with the memory_dvector() function, for three vectors: the generalized system function vector, F(x(t)); the block operational function vector, f(x(t)); and the system signal vector, x(t). The number of elements to be allocated (n) is the size of the system of equations (23.1). The incoming vector “x” is then assigned to “x_vec”. The developer should be aware that the local variables “f_vec”, “f_vec”, and “x_vec” are concerned with CSystemModel-centric code, whereas the incoming arguments to funcv(), “x” and “f”, are related to CNewtonMethod-centric code.

The next step is to determine the functional operation vector f(x(t)), which in conjunction with x(t) can complete the generalized system function vector (23.1). In general, i.e., for an arbitrary time point, t, the functional operation vector f(x(t)) is composed of the output of the functional block operations f_i(x(t)), for i ∈ [0, s − 1], where the input arguments to the blocks and upon which the block operations are performed are the components x_i(t) of the system signal vector, x(t). The function vector, f(x(t)), is returned by the DetermineSystemEquationsFunctionOperationVector() function, which, being a member function of the CSystemModel class, is called upon the CSystemModel object via pointer-to-DiagramEngDoc, “pDoc”. Finally, the generalized system function vector F(x(t)) = x(t) − f(x(t)) is formed, represented by “f_vec” and written to the “f” variable to be returned to the calling environment, i.e., to the functions fmin() or fdjac() called from within the Newton-method-based solver newt() (see Table 23.1 for the function call tree). That is, given an input system signal vector x(t), the output generalized system vector F(x(t)) is returned.

- 5. The function fdjac() makes use of the fabs() function, hence add, #include <math.h>, at the top of the “NewtonMethod.cpp” source file beneath the inclusion of the “NewtonMethod.h” header file.

- 6. The funcv() function shown earlier makes use of a pointer-to-CDiagramEngDoc, “pDoc”; hence, include “DiagramEngDoc.h” at the top of the “NewtonMethod.cpp” source file.

- 7. The double version of the PrintVector() function of the CNewtonMethod class needs to be altered to print the vector within an AfxMessageBox(), as shown in the following. This is identical to the double version of the PrintVector() function defined in the “DiagramEngDoc.cpp” file; it is added here to the CNewtonMethod class for completeness.

```cpp
int CNewtonMethod::PrintVector(double *v, int ncols)
{
    int i;
    CString sMsg;        // main msg string
    CString sMsgTemp;    // temp msg string
    UINT nType = MB_OK;  // style of msg. box
    UINT nIDhelp = 0;    // help context ID for the msg.
    // If the vector is NULL then return.
    if(v == NULL)
```
