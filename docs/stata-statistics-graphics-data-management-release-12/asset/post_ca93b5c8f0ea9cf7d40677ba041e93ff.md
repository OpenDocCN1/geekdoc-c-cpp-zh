
## To summarize.

- 1. In statistical applications, we believe that equilibration burns too much computer time and adds too much code complexity for the extra accuracy it delivers. This is a judgment call, and we would probably recommend the use of equilibration were it computationally free.

- 2. If you are going to use equilibration, there is nothing numerically wrong with simply equilibrating matrices in all cases, including those in which equilibration is not necessary. The advantages of this is that you will gain the precision to be had from equilibration while still keeping your code reasonably simple.

- 3. If you wish to minimize execution time, then you want to perform the minimum amount of equilibration possible and write code to deal efficiently with each case: (1) no equilibration, (2) row equilibration, (3) column equilibration, and (4) row and column equilibration. The defaults used by LAPACK and incorporated in Mata's `_perhapsequil*()` routines are

  - a. Perform row equilibration if min(r)/max(r) < .1, or if min(abs(A)) < epsilon(100), or if min(abs(A)) > 1/epsilon(100).

  - b. After performing row equilibration, perform column equilibration if min(c)/max(c) < .1, where c is calculated on r*A, the row-equilibrated A, if row equilibration was performed.

## The _equil*() family of functions

The _equil*() family of functions performs equilibration as follows:

_equilrc(A, r, c) performs row equilibration followed by column equilibration; it returns in r and in c the row- and column-scaling factors, and it modifies A to be the fully equilibrated matrix r*A*c.

_equilr(A, r) performs row equilibration only; it returns in r the row-scaling factors, and it modifies A to be the row-equilibrated matrix r*A.

_equilc(A, c) performs column equilibration only; it returns in c the row-scaling factors, and it modifies A to be the row-equilibrated matrix A*c.

Here is code to solve Ax = b using the fully equilibrated form, which damages A in the process:

```
_equilrc(A, r, c)
x = c:*lusolve(A, r:*b)
```

## The _perhapsequil*() family of functions

The _perhapsequil*() family of functions mirrors _equil*(), except that these functions apply the rules mentioned above for whether equilibration is necessary.

Here is code to solve Ax = b, which may damage A in the process:

```
result = _perhapsequilr(A, r, c)
if (result==0) x = lusolve(A, b)
else if (result==1) x = lusolve(A, r:*b)
else if (result==2) x = c:*lusolve(A, b)
else if (result==3) x = c:*lusolve(A, r:*b)
```

As a matter of fact, the _perhapsequil*() family returns a vector of 1s when equilibration is not performed, so you could code

```
(void) _perhapsequilrc(A, r, c)
x = c:*lusolve(A, r:*b)
```

but that would be inefficient.

## rowscalefactors() and colscalefactors()

rowscalefactors(A) and colscalefactors(A) return the scale factors (reciprocals of row and column maximums) to perform row and column equilibration. These functions are used by the other functions above and are provided for those who wish to write their own equilibration routines.

## Conformability

| Function | Input | Output |
|---|---|---|
| _equilrc(A, r, c) | A: m × n | A: m × n (modified), r: m × 1, c: 1 × n |
| _equilr(A, r) | A: m × n | A: m × n (modified), r: m × 1 |
| _equilc(A, c) | A: m × n | A: m × n (modified), c: 1 × n |
| _perhapsequilrc(A, r, c) | A: m × n | A: m × n (modified), r: m × 1 (unmodified if result = 0), c: 1 × n, result: 1 × 1 |
| _perhapsequilr(A, r) | A: m × n | A: m × n (modified), r: m × 1 (unmodified if result = 0), result: 1 × 1 |
| _perhapsequilc(A, c) | A: m × n | A: m × n (unmodified if result = 0), c: 1 × n, result: 1 × 1 |
| rowscalefactors(A) | A: m × n | result: m × 1 |
| colscalefactors(A) | A: m × n | result: 1 × n |

## Diagnostics

Scale factors used and returned by all functions are calculated by rowscalefactors() and colscalefactors(A). The functions are defined as 1:/rowmaxabs(A) and 1:/colmaxabs(A), with missing values changed to 1. Thus rows or columns that contain missing or are entirely zero are defined to have scale factors of 1.

Equilibration functions do not equilibrate rows or columns that contain missing or all zeros.

The _equil*() functions convert A to an array if A was a view. The Stata dataset is not changed.

The _perhapsequil*() functions convert A to an array if A was a view and returned is nonzero. The Stata dataset is not changed.

## Also see

[M-4] matrix — Matrix functions

## Title

## [M-5] error( ) — Issue error message

### Syntax

```
real scalar    error(real scalar rc)
void           _error(real scalar errnum)
void           _error(string scalar errtxt)
void           _error(real scalar errnum, string scalar errtxt)
```

### Description

error(rc) displays the standard Stata error message associated with return code rc and returns rc; see [P] error for a listing of return codes. error() does not abort execution; standard usage is exit(error(rc)).

_error() aborts execution and produces a traceback log.

_error(errnum) produces a traceback log with standard Mata error message errnum; see [M-2] errors for a listing of the standard Mata error codes.

_error(errtxt) produces a traceback log with error number 3498 and custom text errtxt.

_error(errnum, errtxt) produces a traceback log with error number errnum and custom text errtxt.

If errtxt is specified, it should contain straight text; SMCL codes are not interpreted.

### Remarks

Remarks are presented under the following headings:
Use of _error()
Use of error()

### Use of _error()

_error() aborts execution and produces a traceback log:

```
: myfunction(A,B)
   mysub():
      3200  conformability error
   myfunction():
      -  function returned error
<istmt>:     -  function returned error
r(3200);
```

The above output was created because function mysub() contained the line

```
_error(3200)
```

and 3200 is the error number associated with the standard message “conformability error”; see [M-2] errors. Possibly, the code read

```
if (rows(A)==rows(B) | cols(A)==cols(B)) {
    _error(3200)
}
```

Another kind of mistake might produce

```
: myfunction(A,B)
  mysub():  3498  zeros on diagonal not allowed
          -  function returned error
  myfunction(): <istmt>:  -  function returned error
r(3498);
```

and that could be produced by the code

```
if (diagCnt(A)==0) {
    _error("zeros on diagonal not allowed")
}
```

If we wanted to produce the same text but change the error number to 3300, we could have coded

```
if (diagCnt(A)==0) {
    _error(3300, "zeros on diagonal not allowed")
}
```

Coding _error() is not always necessary. In our conformability-error example, imagine that more of the code read

```
...
if (rows(A)==rows(B) | cols(A)==cols(B)) {
    _error(3200)
}
C = A + B
...
```

If we simplified the code to read

```
...
C = A + B
...
```

the conformability error would still be detected because + requires p-conformability:

```
: myfunction(A,B)
          +:  3200  conformability error
  mysub():  -  conformability error
  myfunction():  -  function returned error
          <istmt>:  -  function returned error
r(3200);
```

Sometimes, however, you must detect the error yourself. For instance,

```
...
if (rows(A)!=rows(B) | cols(A)!=cols(B) | rows(A)!=2*cols(A)) {
    _error(3200)
}
C = A + B
...
```

We assume we have some good reason to require that A has twice as many rows as columns. +, however, will not require that, and perhaps no other calculation we will make will require that, either. Or perhaps it will be subsequently detected, but in a way that leads to a confusing error message for the caller.

### Use of error()

error(r) does not cause the program to terminate. Standard usage is

```
exit(error(r))
```

such as

```
exit(error(503))
```

In any case, error() does not produce a traceback log:

```
: myfunction(A,B)
conformability error
r(503);
```

error() is intended to be used in functions that are subroutines of ado-files:

```
program example
    version 12
    ...
    mata: nfunction("mat1", "mat2")
    ...
end

version 12
mata:
void nfunction(string scalar matname1, string scalar matname2)
{
    ...
    A = st_matrix(matname1)
    B = st_matrix(matname2)
    if (rows(A)!=rows(B) | cols(A)!=cols(B) | rows(A)!=2*cols(A)) {
        exit(error(503))
    }
    C = A + B
    ...
}
end
```

This way, when the example command is used incorrectly, the user will see

```
. example
...
conformability error
r(503);
```
