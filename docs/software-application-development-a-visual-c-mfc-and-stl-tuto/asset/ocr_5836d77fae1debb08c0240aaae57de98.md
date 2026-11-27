```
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
    delete [ ] x;
    x = NULL;
}

return valid;
```

The call to newt() is made to obtain the vector x(t), i.e., the root x(t) that satisfies (23.1). Initially a CNewtonMethod object, "probObj", is instantiated, passing the time-based arguments, "t_cnT", "t", and "delta_t", as parameters; this is done since newt() indirectly calls funcv(), in which the generalized system function vector F(x(t)) = x(t) - f(x(t)) is formed, and this is composed of the block operational function vector f(t()), which itself is determined by invoking the block OperateOnData(int t, double t, double delta_t) methods, taking the three time-based arguments.

Thereafter memory for a local vector "x" is allocated, and the contents of the system vector, "x_vec", representing x(t) in (23.1), are then written to "x" in preparation for the call to newt(). At t = t0, the incoming vector, x(t0), is that determined by the function call to DetermineSystemEquationsSignalVector() made in the calling environment: SignalPropagationSystemOfEquations(). After the call to newt(), the solution vector or root x(t) of (23.1), represented by "x", is written to x(i), i.e., "x_vec", and this is then passed back to the calling environment (through the parameter list) and assigned to the component signal vectors using AssignSystemEquationsSignalVector() (within SignalPropagationSystemOfEquations()).

An aside: the developer should be aware that the vector "x" and the size of the system of equations, "nrows", are passed to newt(), wherein vectors have memory allocated from offset "0" to "nrows - 1". In the original newt()-based code of Press et al. [1], array indices "1" to "n" are used, but in Ref. [2] and in the object-oriented transformation to C++-like code, array indices "0" to "n - 1" are used.

# 23.4.2 ADDITION OF THE CNewtonMethod CLASS WITH MEMBER DECLARATIONS

The Newton-method-based member methods and variables need to be declared in the CNewtonMethod class. Hence, add a new generic class to the DiagramEng project with the name "CNewtonMethod": this results in a new source and header file, titled "NewtonMethod.cpp" and "NewtonMethod.h", respectively, being added to the project.