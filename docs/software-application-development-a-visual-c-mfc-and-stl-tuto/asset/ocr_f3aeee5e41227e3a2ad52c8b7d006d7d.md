+   1. Add (by copying and pasting) the implementations of the functions fdjac(), fmin(), lnsrch(), lubksb(), ludcmp(), newt(), the memory management functions, and the destructor, as shown earlier in "Newton.cpp" of the Win32 Console Application project, to the "NewtonMethod.cpp" source file of the Diagram Engine project.

+   2. Include the "assert.h" header file at the top of the "NewtonMethod.cpp" source file, since the system-provided assert() function is introduced for the newt()-related source code for diagnostic purposes; the manual implementations of the assertions are introduced later.

+   3. Edit the new construction function as shown in the following to initialize the member variables "m_t_cnt", "m_t", "m_delta_t", and "fvec".

```
```cpp
CNewtonMethod::CNewtonMethod(int t_cnt, double t, double delta_t)
{
    // Init time-based parameters
    m_t_cnt = t_cnt;
    m_t = t;
    m_delta_t = delta_t;

    // Init the fvec that is "communicated" by the fns within the class.
    fvec = NULL;
}```
```

+   4. The CNewtonMethod::funcv(int n, double *x, double *f) function is called directly from fmin() and fdjac() as indicated by the function call tree shown in Table 23.1. Add the definition of the CNewtonMethod::funcv() function as shown in the following to the project, to return F(x(t)) given x(t) where the corresponding variables, "f" and "x", are used, respectively.

```
```cpp
void CNewtonMethod::funcv(int n, double *x, double *f)
{
    int i;

    int valid;
    double *f_vec = NULL; // vector that receives F(x)
    of F(x) = x - f(x), when working with CSystemModel fns.
    double *f_vec = NULL; // vector that receives f(x)
    of F(x) = x - f(x), when working with CSystemModel fns.
    double *x_vec = NULL; // vector that receives x of F(x) = x - f(x),
    when working with CSystemModel fns.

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
    for(i=0; i<n; i++)```
```