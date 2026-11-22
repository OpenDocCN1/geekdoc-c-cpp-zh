```
```
## L-BFGS-B 1.0000 1.0000 2.264e-13 47 47 NA
## hcbysq 1.0000 1.0000 2.445e-13 290 NA NA
## nm 1.0000 1.0000 3.974e-12 NA NA 23
## hjkb 1.0000 0.9999 2.618e-09 540 NA 19
## epg 0.9998 0.9996 3.096e-08 141 NA 112
## smkb 1.0003 1.0004 4.269e-07 120 NA NA
## nmkb 1.0003 1.0004 4.269e-07
```
```

```
```
convergence 2 TRUE TRUE 0.004
## alminb 0 TRUE TRUE 0.004
## Rcgmin 2 TRUE TRUE 0.032
## ucminf 0 TRUE TRUE 0.000
## bmqa 0 TRUE TRUE 0.000
## BFGS 0 TRUE TRUE 0.000
## CG 0 TRUE TRUE 0.000
## Nelder-Mead 0 TRUE TRUE 0.000
## L-BFGS-B 0 TRUE TRUE 0.000
## hcbysq 0 TRUE TRUE 0.004
## nm 0 TRUE TRUE 0.000
## hjkb 0 TRUE TRUE 0.008
## epg 0 TRUE TRUE 0.060
## smkb 0 FALSE TRUE 0.004
## nmkb 0 FALSE TRUE 0.004
```
```

optim() allows a very quick comparison of how well methods work on particular classes of problem. It should not, of course, be used in this way for obtaining solutions on a production basis. In the present example, we see that we could use any of the first half dozen methods satisfactorily.

# 9.2 Some other function minimization packages

The collection of packages for R is large and fluid. Those in what I consider the primary collection, the Comprehensive R Archive Network or CRAN, must satisfy regular build tests, so sometimes disappear from the collection. Overall, the size of the collection is growing. There are, moreover, many other repositories and collections, some are excellent and others are of dubious value. Thus my comments here are directed to some tools that I consider useful.

# 9.2.1 nloptr and nloptrwrap

nloptr (Ypma, 2013) is an interface to the NLopt library maintained by Steven G. Johnson of MIT (http://ab-initio.mit.edu/wiki/index.php/NLopt). There is a simplified wrapper for this called nloptrwrap (Borchers, 2013). There are a number of optimization tools in NLopt, some of which mirror, and are derived from the same sources as, some of the tools seen above for unconstrained and bounds constrained optimization.

```
```
require(nloptrwrap)
## Loading required package: nloptrwrap
## Loading required package: nloptr
## Attaching package: 'nloptrwrap'
##
```
```