# deriv_init.h(), ...scale(), ...bounds(), ...search()

```
void    deriv_init_h(D, real rowvector h)
void    deriv_init_scale(D, real rowvector s)
void    deriv_init_bounds(D, real rowvector minmax)
void    deriv_init_search(D, search)
real rowvector deriv_init_h(D)
real rowvector deriv_init_scale(D)
real rowvector deriv_init_bounds(D)
string scalar deriv_init_search(D)
```

deriv_init.h(D, h) sets the h values used to compute numerical derivatives.

deriv_init.scale(D, s) sets the starting scale values used to compute numerical derivatives.

deriv_init.bounds(D, minmax) sets the minimum and maximum values used to search for optimal scale values. The default is minmax = (1e-8, 1e-7).

deriv.init_search(D, "interpolate") causes deriv() to use linear and quadratic interpolation to search for an optimal delta for computing the numerical derivatives. This is the default search method.

deriv_init_search(D, "bracket") causes deriv() to use a bracketed quadratic formula to search for an optimal delta for computing the numerical derivatives.

deriv_init_search(D, "off") prevents deriv() from searching for an optimal delta.

deriv_init.h(D) returns user-specified h values.

deriv_init.scale(D) returns the user-specified starting scale values.

deriv_init.bounds(D) returns the user-specified search bounds.

deriv_init.search(D) returns the currently set search method.

# deriv_init.verbose()

```
void    deriv_init.verbose(D, verbose)
string scalar deriv_init.verbose(D)
```

deriv_init.verbose(D, verbose) sets whether error messages that arise during the execution of deriv() or _deriv() are to be displayed. Setting verbose to "on" means that they are displayed; "off" means that they are not displayed. The default is "on". Setting verbose to "off" is of interest only to users of _deriv().

deriv_init.verbose(D) returns the current value of verbose.