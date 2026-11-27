
### 23.3.3.2 Case 2

The second case (PROBLEM_TYPE = 1) involves the vector function of a vector variable

\( F(x) = \begin{bmatrix} F_0(x) \\ F_1(x) \end{bmatrix} = \begin{bmatrix} x_0 + 2 \\ x_1^2 - 1 \end{bmatrix} \) (23.3)

The solution, x*, to the equation F(x) = 0, differs for different initial values x0, e.g., for x0 = [5, 5]^T, x* = [-2, 1]^T, and for x0 = [-5, -5]^T, x* = [-2, -1]^T.

### 23.3.3.3 Case 3

The third case (PROBLEM_TYPE = 2) involves the linear function represented by Equations 22.1 through 22.7 and Figure 22.1, i.e.,

\( F(x) = \begin{bmatrix} F_0(x) \\ F_1(x) \\ F_2(x) \\ F_3(x) \end{bmatrix} = \begin{bmatrix} x_0 - f_0 \\ x_1 - x_0 - x_3 \\ x_2 - k_2 x_1 \\ x_3 - k_3 x_2 \end{bmatrix} = \begin{bmatrix} x_0 - 1 \\ x_1 - x_0 - x_3 \\ x_2 - 2x_1 \\ x_3 - 3x_2 \end{bmatrix} \) (23.4)

The reader will notice that a constant function f0 = 1 and gain constants k2 = 2 and k3 = 3 are used. The solution or root of the equation F(x) = 0 is x* = [1, -0.2, -0.4, -1.2]^T.

### 23.3.3.4 Case 4

The fourth case (PROBLEM_TYPE = 3) involves the nonlinear vector function

\( F(x) = \begin{bmatrix} F_0(x) \\ F_1(x) \end{bmatrix} = \begin{bmatrix} x_0^2 + x_1^2 - 20 \\ 2x_0 x_1 - 16 \end{bmatrix} \) (23.5)

The solution to the equation F(x) = 0, for choices of x0 in a (sufficiently large) neighborhood of the solution, is x* = [2, 4]^T.

### 23.3.3.5 Case 5

The fifth case (PROBLEM_TYPE = 4) involves the nonlinear vector function provided by Fisher [4] (p. 77), i.e.,

\( F(x) = \begin{bmatrix} F_0(x) \\ F_1(x) \end{bmatrix} = \begin{bmatrix} x_0 \cos(x_1 + 1) \\ e^{-x_0} \sin(x_1 / 2) - 1 \end{bmatrix} \) (23.6)

where the solution to the equation F(x) = 0, is to three decimal places, x* = [2.156, 4.230]^T.

## 23.4 ADDING THE NEWTON-METHOD-BASED SOLVER TO THE DiagramEng PROJECT

Now the object-oriented Newton-method-based code presented in the previous section needs to be added to the DiagramEng project, such that when feedback loops are detected in the model, the SignalPropagationSystemOfEquations() function is called and the NewtonSolver() function is then invoked to compute the system represented by (23.1), for each time-step of the simulation. The general steps involved to augment the DiagramEng project with the Newton-method-centric code are as listed, while specific details are provided in the sections that follow:

- 1. Addition of details to complete the NewtonSolver() function
- 2. Addition of the CNewtonMethod class with member declarations
- 3. Addition of the CNewtonMethod class member function definitions
- 4. Changes to be made to resolve exiting the program prematurely
- 5. Addition of the manual assertion functions to the project

### 23.4.1 ADDITION OF DETAILS TO COMPLETE THE NewtonSolver() FUNCTION

Chapter 22 introduced the placeholder function CSystemModel::NewtonSolver() to be completed once the Newton-method-based code of Press et al. [12] was shown to work in an object-oriented manner as mentioned earlier.

- 1. The NewtonSolver() function may now be completed as shown in the following, to instantiate a CNewtonMethod object, upon which the function newt() is called to invoke the globally convergent Newton-method-based computational procedure.
- 2. Include the soon-to-be-added (see the following) "NewtonMethod.h" header file at the top of the "SystemModel.cpp" source file, i.e., add, #include "NewtonMethod.h", since the CSystemModel() function instantiates a CNewtonMethod object.

```cpp
int CSystemModel::NewtonSolver(int nrows, double *x_vec, int t_cnt,
                               double t, double delta_t)
{
  int i;

  int check;
  int valid = 1;
  double *x = NULL;
  CNewtonMethod probObj(t_cnt, t, delta_t); // a problem object upon
                                            // which newt() is called

  // MEMORY ALLOC
  x = new double[nrows];
  if(!x)
  {
    valid = 0;
    return valid;
  }

  // Prepare x for newt() using x_vec
  for(i=0; i<nrows; i++)
  {
    x[i] = x_vec[i];
  }

  // Check input to newt()
  ////probObj.PrintVector(x, nrows);

  // CALL newt() TO OBTAIN THE VECTOR x THAT SATISFIES F(x) = x - f(x)
  // (x = 0)
  valid = probObj.newt(x, nrows, &check);
  if(valid != 1) // if valid != 1 then newt() is in error
  {
    valid = 0;
    ////probObj.PrintVector(x, nrows);
  }

  // Prepare the solution vector x_vec from the vector x returned by
  // newt() if newt() not in error.
  if (valid == 1)
  {
    for (i=0; i<nrows; i++)
    {
      x_vec[i] = x[i];
    }
  }

  // Check output from newt()
  // probObj.PrintVector(x_vec, nrows); // print the vector x_vec of
  // type double

  // MEMORY DELETE
  if (x != NULL)
  {
    delete[] x;
    x = NULL;
  }

  return valid;
}
```

The call to newt() is made to obtain the vector x(t), i.e., the root x(t) that satisfies (23.1). Initially a CNewtonMethod object, "probObj", is instantiated, passing the time-based arguments, "t_cnt", "t", and "delta_t", as parameters; this is done since newt() indirectly calls funcv(), in which the generalized system function vector F(x(t)) = x(t) - f(x(t)) is formed, and this is composed of the block operational function vector f(t()), which itself is determined by invoking the block OperateOnData(int t, double t, double delta_t) methods, taking the three time-based arguments.

Thereafter memory for a local vector "x" is allocated, and the contents of the system vector, "x_vec", representing x(t) in (23.1), are then written to "x" in preparation for the call to newt(). At t = t0, the incoming vector, x(t0), is that determined by the function call to DetermineSystemEquationsSignalVector() made in the calling environment: SignalPropagationSystemOfEquations(). After the call to newt(), the solution vector or root x(t) of (23.1), represented by "x", is written to x(i), i.e., "x_vec", and this is then passed back to the calling environment (through the parameter list) and assigned to the component signal vectors using AssignSystemEquationsSignalVector() (within SignalPropagationSystemOfEquations()).

An aside: the developer should be aware that the vector "x" and the size of the system of equations, "nrows", are passed to newt(), wherein vectors have memory allocated from offset "0" to "nrows - 1". In the original newt()-based code of Press et al. [1], array indices "1" to "n" are used, but in Ref. [2] and in the object-oriented transformation to C++-like code, array indices "0" to "n - 1" are used.

### 23.4.2 ADDITION OF THE CNewtonMethod CLASS WITH MEMBER DECLARATIONS

The Newton-method-based member methods and variables need to be declared in the CNewtonMethod class. Hence, add a new generic class to the DiagramEng project with the name "CNewtonMethod": this results in a new source and header file, titled "NewtonMethod.cpp" and "NewtonMethod.h", respectively, being added to the project.

- 1. Edit the header file to have a similar structure to "Newton.h" introduced earlier, to result in the "NewtonMethod.h" header file shown in the following. Note that the manual assertion functions are added to the project later to the "DiagramEngDoc.cpp/h" files and hence are omitted from the "NewtonMethod.cpp/h" files.
- 2. Add three new private member variables to the CNewtonMethod class, as shown in bold in the following, to retain time-based information, i.e., an integer, "m_t_cnt", a double, "m_t" and a double, "m_delta_t". These are used to communicate the time-based parameter values from the CSystemModel-centric code to the CNewtonMethod-centric code (as described earlier).
- 3. Add a new public constructor function prototype to the CNewtonMethod class, i.e., CNewtonMethod::CNewtonMethod(int t_cnt, double t, double delta_t) taking three time-based arguments, as shown in bold in the following.
- 4. Add a new public function prototype to the CNewtonMethod class, i.e., int CNewtonMethod::CheckJacobian(double **fjac, int nrows, int ncols), as shown in bold in the following. This diagnostic function will be added to the project toward the end of the section.

```cpp
// NewtonMethod.h: interface for the CNewtonMethod class.
//
/////////////////////////////////////////////////////////////////////////////

#if !defined(AFX_NEWTONMETHOD_H__DC19AFC4_3263_4690_8914_B7F21D652DBD__INCLUDED_)
#define AFX_NEWTONMETHOD_H__DC19AFC4_3263_4690_8914_B7F21D652DBD__

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000

// Constant Values Replacing Defined Vars in Numerical Recipes
const int MAXITS = 200; // max no. of iterations used in newt()
const double ALF = 1.0e-4; // used to ensure suff. decr in fn value, used in lnsrch()
const double BFFP = 1.0e-4; // epsilon
const double TOLX = 1.0e-20; // smallest value used in ludcmp()
const double GSC = 1.0e-4; // sets the cgce criterion on fn vals, used in newt()
const double TOLMIN = 1.0e-6; // sets the criterion for deciding whether spurious cgce to a min of fmin has occurred, used in newt()
const double TOLX = 1.0e-7; // cgce criterion on delta_x, used in lnsrch() and newt()
const double STPMX = 100.0; // scaled max step length allowed in line search, used in newt()

// Merging of nrutil.h code into the Newton.h file
static double sqrarg;
#define SQRA(a) ((sqrarg = (a)) == 0.0 ? 0.0 : sqrarg*sqrarg)
static double maxarg1, maxarg2;
#define FMAXA(a,b) (maxarg1 = (a), maxarg2 = (b), (maxarg1) > (maxarg2) ? (maxarg1) : (maxarg2))
// Static vars
static int prec = 15;

// Classes
class CNewtonMethod
```
