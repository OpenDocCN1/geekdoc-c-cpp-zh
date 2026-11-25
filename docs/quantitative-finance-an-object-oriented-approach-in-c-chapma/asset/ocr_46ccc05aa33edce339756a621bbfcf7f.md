```
template <class F> class NewtonRaphson
```

where F is a user-defined class representing the function f, i.e. F must provide a member returning the function value

```
Array<double,1> operator()( Array<double,1> x)
```

a member returning the Jacobian matrix

```
Array<double,2> Jacobian(Array<double,1> x)
```

and the member functions

```
int argdim() // The dimension of the argument vector.
int redim() // The dimension of the result vector.
```

Note that this template is not as general as the one in the previous section: The function is explicitly assumed to be taking as its argument a Blitz++ Array of doubles and returning a Blitz++ Array of doubles. The NewtonRaphson constructor

```
NewtonRaphson(F& xf,double xeps,
unsigned long xmaxit = 100000)
```

takes as its arguments the function object, the desired accuracy and the maximum number of iterations of the algorithm. Once the problem is set up, calling the member function

```
Array<double,1> solve(Array<double,1>& x,
const Array<double,1>& x0)
```

of NewtonRaphson returns a solution to (2.66), if found. Here x is the starting point of the root search and y0 is the target function value y0. Note that the algorithm terminates if either the current point x no longer changes by more than the desired accuracy, or the target function value is achieved within the desired accuracy. If the maximum number of iterations is exceeded in search for a solution, NewtonRaphson will throw a std::runtime_error exception.

If implementing the Jacobian of the function f explicitly is too tedious, a class providing only the function value via the operator() () can be "decorated"29 with a Jacobian calculated numerically by finite differences using the NumericalJacobian template also provided in NewtonRaphson.hpp.

The file NewtonRaphson_example.cpp gives an usage example for this template as well as the template NumericalJacobian. Note that when the function is not monotonic, (2.66) may have multiple solutions. In this case, which solution is found depends on the starting point. This template is also used, for example, for fitting a term structure of interest rates to data (see Section 2.6.3, below).

# 2.5.3 Brent's line search and Powell's minimisation algorithm

Many financial problems involve non-linear optimisation in multiple dimensions. For example, calibrating models to market data might be done by minimis-

29 This is an application of the "Decorator" object-oriented design pattern, described in the seminal book of Gamma, Helm, Johnson and Vlissides (1995), with the only modification that the additional functionality is not added dynamically at run-time, but rather at compile-time because for efficiency reasons we are working with templates rather than inheritance.