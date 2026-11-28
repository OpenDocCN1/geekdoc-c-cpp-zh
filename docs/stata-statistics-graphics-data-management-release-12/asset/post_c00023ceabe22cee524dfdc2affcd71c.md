
## [M-5] display() — Display text interpreting SMCL.

### Syntax
```
void display(string colvector s)
void display(string colvector s, real scalar asis)
```

### Description
display(s) displays the string or strings contained in s.

display(s, asis) does the same thing but allows you to control how SMCL codes are treated. display(s, 0) is equivalent to display(s); any SMCL codes are honored.

display(s, asis), asis ≠ 0, displays the contents of s exactly as they are. For instance, when asis ≠ 0, "{it}" is just the string of characters {, i, t, and } and those characters are displayed; {it} is not given the SMCL interpretation of enter italic mode.

### Remarks
When s is a scalar, the differences between coding : display(s) and coding : s are

- 1. display(s) will not indent s; s by itself causes s to be indented by two spaces.
- 2. display(s) will honor any SMCL codes contained in s; s by itself is equivalent to display(s, 1). For example, : s = "this is an {it:example}" : display(s) this is an example : s this is an {it:example}
- 3. When s is a vector, display(s) simply displays the lines, whereas s by itself adds the lines with row and column numbers:

```
: s = ("this is line 1" \\ "this is line 2")
: display(s)
this is line 1
this is line 2
:
| 1 |
|-----+-----|
1 | this is line 1 |
2 | this is line 2 |
|-----+-----|
```

Another alternative to `display()` is `printf()`: see [M-5] `printf()`. When `s` is a scalar, `display()` and `printf()` do the same thing:

```
: display("this is an {it:example}")
this is an example
: printf("%s", "this is an {it:example}")
this is an example
```

`printf()` however, will not allow `s` to be nonscalar; it has other capabilities.

### Conformability
| | |
|---|---|
| display(s, asis): | |
| s: | k × 1 |
| asis: | 1 × 1 (optional) |
| result: | void |

### Diagnostics
None.

### Also see
- [M-5] displayas() — Set display level
- [M-5] displayflush() — Flush terminal-output buffer
- [M-5] printf() — Format output
- [M-4] io — I/O functions

## [M-5] displayas() — Set display level

### Syntax
```
void displayas(string scalar level)
```

where level may be

| level | Minimum abbreviation |
|---|---|
| "result" | "res" |
| "text" | "txt" |
| "error" | "err" |
| "input" | "inp" |

### Description
displayas(level) sets whether and how subsequent output is to be displayed.

### Remarks
If this function is never invoked, then the output level is result. Say that Mata was invoked in such a way that all output except error messages is being suppressed (for example, quietly was coded in front of the mata command or in front of the ado-file that called your Mata function). If output is being suppressed, then Mata output is being suppressed, including any output created by your program. Say that you reach a point in your program where you wish to output an error message. You coded

```
printf("err:you made a mistake\n")
```

Even though you coded the SMCL directive (err:), the error message will still be suppressed. SMCL determines how something is rendered, not whether it is rendered. What you need to code is

```
displayas("err")
printf("err:you made a mistake\n")
```

Actually, you could code

```
displayas("err")
printf("you made a mistake\n")
```

because, in addition to setting the output level (telling Stata that all subsequent output is of the specified level), it also sets the current SMCL rendering to what is appropriate for that kind of output. Hence, if you coded

```
displayas("err")
printf("res:you made a mistake\n")
```

the text you made a mistake would appear in the style of results despite any quietly attempting to suppress output. Coding the above is considered bad style.

### Conformability
| | |
|---|---|
| displayas(level): | |
| level: | 1 × 1 |
| result: | void |

### Diagnostics
displayas(level) aborts with error if level contains an inappropriate string.

### Also see
- [M-5] printf() — Format output
- [M-5] display() — Display text interpreting SMCL
- [M-4] io — I/O functions

## [M-5] displayflush() — Flush terminal-output buffer

### Syntax
```
void displayflush()
```

### Description
To achieve better performance, Stata buffers terminal output, so, within a program, output may not appear when a display() or printf() command is executed. The output might be held in a buffer and displayed later.

displayflush() forces Stata to display all pending output at the terminal. displayflush() is rarely used.

### Remarks
See [M-5] printf() for an example of the use of displayflush().

Use of displayflush() slows execution. Use displayflush() only when it is important that output be displayed at the terminal now, such as when providing messages indicating what your program is doing.

### Diagnostics
None.

### Also see
- [M-5] printf() — Format output
- [M-5] display() — Display text interpreting SMCL
- [M-4] io — I/O functions

## [M-5] Dmatrix() — Duplication matrix

### Syntax
```
real matrix Dmatrix(real scalar n)
```

### Description
Dmatrix(n) returns the n^2 × n(n+1)/2 duplication matrix D for which D*vech(X) = vec(X), where X is an arbitrary n × n symmetric matrix.

### Remarks
Duplication matrices are frequently used in computing derivatives of functions of symmetric matrices. Section 9.5 of Lütkepohl (1996) lists many useful properties of duplication matrices.

### Conformability
| | |
|---|---|
| Dmatrix(n): | |
| n: | 1 × 1 |
| result: | n^2 × n(n+1)/2 |

### Diagnostics
Dmatrix(n) aborts with error if n is less than 0 or is missing. n is interpreted as trunc(n).

### Reference
Lütkepohl, H. 1996. Handbook of Matrices. New York: Wiley.

### Also see
- [M-5] Kmatrix() — Commutation matrix
- [M-5] Lmatrix() — Elimination matrix
- [M-5] vec() — Stack matrix columns
- [M-4] standard — Functions to create standard matrices

## [M-5] dsign() — FORTRAN-like DSIGN() function

### Syntax
```
real scalar dsign(real scalar a, real scalar b)
```

### Description
dsign(a, b) returns a with the sign of b, defined as |a| if b >= 0 and -|a| otherwise.

This function is useful when translating FORTRAN programs.

The in-line construction

```
(b >= 0 ? abs(a) : -abs(a))
```

is clearer. Also, differentiate carefully between what dsign() returns (equivalent to the above construction) and signum(b)*abs(a), which is almost equivalent but returns 0 when b is 0 rather than abs(a). (Message: dsign() is not one of our favorite functions.)

### Conformability
| | |
|---|---|
| dsign(a, b): | |
| a: | 1 × 1 |
| b: | 1 × 1 |
| result: | 1 × 1 |

### Diagnostics
- dsign(., b) returns . for all b.
- dsign(a, .) returns abs(a) for all a.

### Also see
- [M-5] sign() — Sign and complex quadratic functions
- [M-4] scalar — Scalar mathematical functions

## [M-5] e() — Unit vectors

### Syntax
real rowvector e(real scalar i, real scalar n)

### Description
e(i, n) returns a 1 × n unit vector, a vector with all elements equal to zero except for the ith, which is set to one.

### Conformability
| | |
|---|---|
| e(i, n): | |
| i: | 1 × 1 |
| n: | 1 × 1 |
| result: | 1 × n |

### Diagnostics
e(i, n) aborts with error if n < 1 or if i < 1 or if i > n. Arguments i and n are interpreted as trunc(i) and trunc(n).

### Also see
[M-4] standard — Functions to create standard matrices

## [M-5] editmissing() — Edit matrix for missing values

### Syntax
numeric matrix  editmissing(numeric matrix A, numeric scalar v)
void       _editmissing(numeric matrix a, numeric scalar v)

### Description
editmissing(A, v) returns A with any missing values changed to v.
_editmissing(A, v) replaces all missing values in A with v.

### Remarks
editmissing() and _editmissing() are very fast.
If you want to change nonmissing values to other values, including missing, see [M-5] editvalue().

### Conformability
| | |
|---|---|
| editmissing(A, v): | |
| A: | r × c |
| v: | 1 × 1 |
| result: | r × c |
| _editmissing(A, v): | |
| input: | |
| A: | r × c |
| v: | 1 × 1 |
| output: | |
| A: | r × c |

### Diagnostics
editmissing(A, v) and _editmissing(A, v) change all missing elements to v, including not only . but also .a, .b, ..., .z.

### Also see
[M-5] editvalue() — Edit (change) values in matrix
[M-4] manipulation — Matrix manipulation
