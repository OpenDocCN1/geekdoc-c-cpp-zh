
x_vec[1] = 1; // initial guess
break;
default:
    cout << "\n MyMathProblem(), incorrect problem_type value.\n";
    valid = 0;
    break;
}
if(valid != 0)
{
    // Newton's Method to determine x that satisfied F(x) = 0.
    //ProbObj.newt(x_vec, n, &check, funcv);
    ProbObj.newt(x_vec, n, &check);
    cout << "\n MyMathProblem(), x_vec: \n";
    ProbObj.printVector(x_vec,n);
}
// FREE MEMORY
if(x_vec != NULL)
{
    delete[] x_vec;
    x_vec = NULL;
}
return valid;
}

// Assert coded manually as a fn.
int AssertManualFn(bool expr, char *file_name, int line)
{
    // Check truth of expr.
    if(!(expr))
    {
        // Print a msg to user
        PrintAssertMsg(file_name, line);
        // Native code generation for the fn.
        __asm(int 3);
    }
    return 0;
}

void PrintAssertMsg(char *file_name, int line)
{
    FILE *ofp = NULL; // outfile pointer
    // Print msg. to user
    printf("\n PrintAssertMsg()\n Assertion failed:\n File = %s\n Line = %d\n", file_name, line);
    // Open file for writing
    ofp = fopen("assert_log.txt", "w");
    // Warn if file could not be opened
    if(ofp == NULL)
    {
        cerr << "PrintAssertMsg(): WARNING! 'assert_log.txt' file could not be opened\n";
        cout << "\a"; // sound the alarm
    }
    else
    {
        fprintf(ofp, "Assertion failed, in file = %s, on line = %d.\n",
                file_name, line); // write msg. to file
        fclose(ofp); // close file
    }
}

// -- NEWTON METHOD PNS

// Constructor
CNewtonMethod::CNewtonMethod()
{
    cout << "\nCNewtonMethod() :CNewtonMethod()\n";

    // Init. class member pointer-to-double fvec
    fvec = NULL;
}

// Destructor
CNewtonMethod::~CNewtonMethod()
{
    cout << "\nCNewtonMethod::~CNewtonMethod()\n";

    // Delete pointer-to-double fvec if not already deleted in
    // memory_delete_newt().
    if(fvec != NULL)
    {
        delete[] fvec;
        fvec = NULL;
    }
}

// User-defined function specifying mathematical function F(x) desired to
// be equal to zero and for which x is to be computed.
void CNewtonMethod::funcv(int n, double *x, double *f)
{
    int problem_type = PROBLEM_TYPE;

    // Init
    switch(problem_type)
    {
        case 0: // scalar fn of a scalar var (nonlinear)
            f[0] = x[0]*x[0] - 1;
            break;

        case 1: // vector fn of a vector var (linear
            // and nonlinear)
            f[0] = x[0] + 2;
            f[1] = x[1]*x[1] - 1;
            break;

        case 2: // vector fn of a vector var (linear)
            f[0] = x[0] - 1;
            f[1] = x[1] - x[0] - x[3];
            f[2] = x[2] - 2*x[1];
            f[3] = x[3] - 3*x[2];
            break;

        case 3: // vector fn of a vector var (nonlinear)
            f[0] = x[0]*x[0] + x[1]*x[1] - 20; // satisfied by x0 = 2,
            x1 = 4
            f[1] = 2*x[0]*x[1] - 16;       // satisfied by x0 = 2,
            x1 = 4
            break;
        case 4:
            f[0] = x[0]*cos(x[1]) + 1; // satisfied (approximately) by x0 =
            2.156, x1 = 4.230
            f[1] = (exp(x[0] - 2))*sin(x[1]*0.5) - 1;
            // satisfied (approximately) by x0 = 2.156, x1 = 4.230
            break;
        default:
            cout << "\n CNewtonMethod::funcv(), incorrect problem_type value\n";
            break;
    }
}

// Newton Method: Numerical Recipes in C: Section 9.7
//void CNewtonMethod::newt(float x[], int n, int *check, void(*vecfunc)
//(int, float[], float[]))
void CNewtonMethod::newt(double *x, int n, int *check)
{
    int i;
    int its;
    int j;
    int *indx = NULL;
    double d;
    double den;
    double f;
    double fold;
    double stpmax;
    double sum;
    double test;
    double temp;
    double **fjac = NULL;
    double *g = NULL;
    double *p = NULL;
    double *xold = NULL;

    // MEMORY ALLOC
    indx = memory_ivector(n);
    g = memory_dvector(n);
    p = memory_dvector(n);
    xold = memory_dvector(n);
    fvec = memory_dvector(n);       // global var used (globally) in newt()
    and fmin(), and passed as an arg to fdjac() and funcv().
    fjac = memory_matrix(n,n);

    // nrfuncv = vecfunc;
    f = fmin(x, n);        // fvec is also computed by this call
    test = 0.0;            // test for initial guess being a root. Use a more
    stringent test than simply TOLF.
    for(i=0; i<n; i++)
    {
        if(fabs(fvec[i]) > test)
        {
            test = fabs(fvec[i]);
        }
    }
    if(test < 0.01*TOLF)
    {
        *check = 0;
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }
    for(sum=0.0, i=0; i<n; i++)
    {
        sum += SQR(x[i]);     // calculate stpmax for line searches
    }
    stpmax = STPMX*FMAX(sqrt(sum), (double)n);
    // Start of iteration loop
    for(its = 0; its < MAXITS; its++)
    {
        fdjac(n, x, fvec, fjac);
        for(i=0; i<n; i++)
        {
            for(sum=0.0, j=0; j<n; j++)
            {
                sum += fjac[j][i]*fvec[j];
            }
            g[i] = sum;
        }
        for(i=0; i<n; i++)
        {
            xold[i] = x[i];         // store x
        }
        fold = f;                 // store f
        for(i=0; i<n; i++)
        {
            p[i] = -fvec[i];        // rhs for linear equs
        }
        ludcmp(fjac, n, indx, &d);  // solve linear equs by LU decomp
        lubksb(fjac, n, indx, p);
        // lnsrch returns new x and f. It also calculates fvec at the new
        x when it calls fmin.
        // lnsrch(n, xold, fold, g, p, x, &f, stpmax, check, fmin);
        lnsrch(n, xold, fold, g, p, x, &f, stpmax, check);
        test = 0.0;               // test for cgce on fn vals
        for(i=0; i<n; i++)
        {
            if(fabs(fvec[i]) > test)
            {
                test = fabs(fvec[i]);
            }
        }
    }

    if(test < TOLF)
    {
        *check = 0;
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }

    // Check for gradient of f zero, i.e. spurious cgce.
    if(*check)
    {
        test = 0.0;
        den = FMAX(f, 0.5*n);
        for(i=0; i<n; i++)
        {
            temp = fabs(g[i])*FMAX(fabs(x[i]), 1.0)/den;
            if(temp > test)
            {
                test = temp;
            }
        }
        *check = (test < TOLMIN ? 1 : 0);
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }

    // Test for cgce on delta x
    test = 0.0;
    for(i=0; i<n; i++)
    {
        temp = (fabs(x[i] - xold[i]))/FMAX(fabs(x[i]), 1.0);
        if(temp > test)
        {
            test = temp;
        }
    }

    if(test < TOLX)
    {
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }

    // end "for its"
    nrerror("MAXITS exceeded in newt");
}

// Function Min: Numerical Recipes in C: Section 9.7
double CNewtonMethod::fmin(double *x, int n)
{
    int i;
    double sum;

    // (CNewtonMethod::*nrfuncv) (n, x, fvec);
    funcv(n, x, fvec);
    for(sum = 0.0, i=0; i<n; i++)
    {
        sum += SQR(fvec[i]);
    }

    return 0.5*sum;
}

// Finite Difference Jacobian Method: Numerical Recipes in C: Section 9.7
// void CNewtonMethod::fdjac(int n, float x[], float fvec[], float *df,
// void (*vecfunc)(int, float [], float []))
void CNewtonMethod::fdjac(int n, double *x, double *fvec, double **df)
{
    int i;
    int j;
    double h;
    double temp;
    double *f = NULL;
    // MEMORY ALLOC
    f = memory_dvector(n);
    for(j=0; j<n; j++)
    {
        temp = x[j];
        h = EPS*fabs(temp);
        if(h == 0.0)
        {
            h = EPS; // original NR code
            // h = (double)EPS; // BF altered
        }
        x[j] = temp + h; // trick to reduce finite precision error
        h = x[j] - temp;
        funcv(n, x, f);
        x[j] = temp;
        for(i=0; i<n; i++)
        {
            df[i][j] = (f[i] - fvec[i])/h; // forward difference formula
        }
    }// end for j
    // FREE MEMORY
    if(f != NULL)
    {
        delete[] f;
        f = NULL;
    }
}

// Line Search Method: Numerical Recipes in C: Section 9.7
// void CNewtonMethod::lnsrch(int n, float xold[], float fold, float g[],
// float p[], float x[], float *f, float stpmax, int *check, float (*func)
// (float [], int n))
void CNewtonMethod::lnsrch(int n, double *xold, double fold, double *g,
double *p, double *x, double *f, double stpmax, int *check)
{
    int i;
    double a;
    double alam;
    double alam2;
    double alammin;
    double b;
    double disc;
    double f2;
    double rhs1;
    double rhs2;
    double slope;
    double sum;
    double temp;
    double test;
    double tmplam;
    *check = 0;
    for(sum=0.0, i=0; i<n; i++)
    {
        sum += p[i]*p[i];
    }
    // Scale if attempted step is too big.
    sum = sqrt(sum);
    if(sum > stpmax)
    {
        for(i=0; i<n; i++)
        {
            p[i] *= stpmax/sum;
        }
    }
    for(slope = 0.0, i=0; i<n; i++)
        slope += g[i]*p[i];
    if(slope >= 0.0)
    {
        nrerror("Roundoff problem in lnsrch().");
    }
    // Compute lambda min.
    test = 0.0;
    for(i=0; i<n; i++)
    {
        temp = fabs(p[i])/FMAX(fabs(xold[i]), 1.0);
        if(temp > test)
        {
            test = temp;
        }
    }
    // Always try full Newton step first
    // Assertion (BP altered)
    assert(test != 0.0);
    alam = 1.0;
    // Start of iteration loop
    for(;;)
    {
