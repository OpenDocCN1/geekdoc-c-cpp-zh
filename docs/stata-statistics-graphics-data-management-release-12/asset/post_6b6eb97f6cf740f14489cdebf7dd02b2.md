
### Diagnostics

stata() aborts with error if cmd is too long (exceedingly unlikely), if macro expansion fails, or if execution results in a nonzero return code.

_stata() aborts with error if cmd is too long.

### Also see

- [M-5] mata stata — Execute Stata command
- [M-4] stata — Stata interface functions

## [M-5] stataversion() — Version of Stata being used

### Syntax

```
real scalar stataversion()
real scalar statasetversion()
void statasetversion(real scalar version)
```

Note: the version number is multiplied by 100: Stata 2.0 is 200, Stata 5.1 is 510, and Stata 12.0 is 1200.

### Description

stataversion() returns the version of Stata/Mata that is running, multiplied by 100. For instance, if you have Stata 12 installed on your computer, stataversion() returns 1200.

statasetversion() returns the version of Stata that has been set by the user—the version of Stata that Stata is currently emulating—multiplied by 100. Usually stataversion() == statasetversion(). If the user has set a previous version—say, version 8 by typing version 8 in Stata—statasetversion() will return a number less than stataversion().

statasetversion(version) allows you to reset the version being emulated. Results are the same as using Stata's version command; see [P] version. version, however, is specified as an integer equal to 100 times the version you want.

### Remarks

It is usually not necessary to reset statasetversion(). If you do reset statasetversion(), good form is to set it back when you are finished:

```
current_version = statasetversion()
statasetversion(desired_version)
...
statasetversion(current_version)
```

### Conformability

- stataversion():
- result: 1 x 1
- statasetversion():
- result: 1 x 1
- statasetversion(version):
- version: 1 x 1
- result: void

### Diagnostics

stataversion(version) aborts with error if version is less than 100 or greater than stataversion().

### Also see

- [M-5] bufio() — Buffered (binary) I/O
- [M-5] byteorder() — Byte order used by computer
- [M-4] programming — Programming functions

## [M-5] strdup() — String duplication

### Syntax

```
n * s
s * n
n : * s
s : * n
```

where n is real and s is string.

### Description

There is no strdup() function. Instead, the multiplication operator is used:

3*"example" = "exampleexampleexample"
0*"this" = ""

### Conformability

| | n | s | result |
|---|---|---|---|
| n*s, s*n | 1 × 1 | r × c | r × c |
| n:*s, s:*n | r₁ × c₁ | r₂ × c₂, n and s c-conformable | max(r₁,r₂) × max(c₁,c₂) |

### Diagnostics

If n < 0, the result is as if n = 0: "" is returned.

If n is not an integer, the result is as if trunc(n) were specified.

### Also see

- [M-4] string — String manipulation functions

## [M-5] strlen() — Length of string

### Syntax

```
real matrix strlen(string matrix s)
```

### Description

strlen() returns the length of—the number of characters contained in—the string s.

When s is not a scalar, strlen() returns element-by-element results.

### Remarks

Stata understands strlen() as a synonym for its own length() function, so you can use the function named strlen() in both your Stata and Mata code. Do not, however, use length() in Mata when you mean strlen(). Mata's length() function returns the length (number of elements) of a vector.

### Conformability

| | |
|---|---|
| strlen(s): | |
| r: | r × c |
| result: | r × c |

### Diagnostics

strlen(), when s is a binary string (a string containing binary 0) returns the overall length of the string, not the location of the binary 0. Use strpos(s, char(0)) if you want the location of the binary 0; see [M-5] strpos().

### Also see

- [M-5] strpos() — Find substring in string
- [M-5] fmtwidth() — Width of %fmt
- [M-4] string — String manipulation functions

## [M-5] strmatch() — Determine whether string matches pattern

### Syntax

real matrix strmatch(string matrix s, string matrix pattern)

### Description

strmatch(s, pattern) returns 1 if s matches pattern and 0 otherwise.

When arguments are not scalar, strmatch() returns element-by-element results.

### Remarks

In pattern, * means that 0 or more characters go here and ? means that exactly one character goes here. Thus pattern="**" matches anything and pattern="?p**" matches all strings whose second character is p and whose last character is x.

Stata understands strmatch() as a synonym for its own strmatch() function, so you can use the strmatch() function in both your Stata and Mata code.

### Conformability

| | |
|---|---|
| s | r1 × c1 |
| pattern | r2 × c2, s and pattern r-conformable |
| result | max(r1,r2) × max(c1,c2) |

### Diagnostics

In strmatch(s, pattern), if s or pattern contain a binary 0 (they usually would not), the strings are considered to end at that point.

### Also see

- [M-4] string — String manipulation functions

## [M-5] strtoreal() — Convert real to string

### Syntax

```
string matrix strtoreal(real matrix R)
string matrix strtoreal(real matrix R, string matrix format)
```

### Description

strtoreal(R) returns R as a string using Stata's %9.0g format. strtoreal(R) is equivalent to strtoreal(R, "%9.0g").

strtoreal(R, format) returns R as a string formatted using format.

Leading blanks are trimmed from the result.

When arguments are not scalar, strtoreal() returns element-by-element results.

### Conformability

- strtoreal(R, format):
- R: r1 × c1
- format: r2 × c2, R and format r-conformable (optional)
- result: max(r1,r2) × max(c1,c2)

### Diagnostics

strtoreal(R, format) returns "." if format is invalid.

### Also see

- [M-5] strtoreal() — Convert string to real
- [M-4] string — String manipulation functions

## [M-5] strpos() — Find substring in string

### Syntax

```
real matrix strpos(string matrix haystack, string matrix needle)
```

### Description

strpos(haystack, needle) returns the location of the first occurrence of needle in haystack or 0 if needle does not occur.

When arguments are not scalar, strpos() returns element-by-element results.

### Remarks

When working with binary strings, one can find the location of the binary 0 using strpos(c, char(0)).

### Conformability

| | |
|---|---|
| haystack | r1 × c1 |
| needle | r2 × c2, haystack and needle r-conformable |
| result | max(r1,r2) × max(c1,c2) |

### Diagnostics

strpos(haystack, needle) returns 0 if needle is not found in haystack.

### Also see

- [M-4] string — String manipulation functions

## [M-5] strreverse() — Reverse string

### Syntax

```
string matrix strreverse(string matrix s)
```

### Description

strreverse(s) returns s with its characters in reverse order.

When s is not a scalar, strreverse() returns element-by-element results.

### Remarks

Stata understands strreverse() as a synonym for its own reverse() function, so you can use the strreverse() name in both your Stata and Mata code.

### Conformability

| | r × c |
|---|---|
| s | r × c |
| result | r × c |

### Diagnostics

None.

### Also see

- [M-4] string — String manipulation functions

## [M-5] strtoname() — Convert a string to a Stata name

### Syntax

```
string matrix strtoname(string matrix s, real scalar p)
string matrix strtoname(string matrix s)
```

### Description

strtoname(s, p) returns s translated into a Stata name. Each character in s that is not allowed in a Stata name is converted to an underscore character, _. If the first character in s is a numeric character and p is not 0, then the result is prefixed with an underscore. The result is truncated to 32 characters.

strtoname(s) is equivalent to strtoname(s, 1).

When arguments are not scalar, strtoname() returns element-by-element results.

### Remarks

- strtoname("StataName") returns "StataName".
- strtoname("not a Stata name") returns "not_a_Stata_name".
- strtoname("'0 is off'") returns "_0_is_off".
- strtoname("'0 is off'", 0) returns "0_is_off".

### Conformability

| Function | Variable | Dimension |
| :--- | :--- | :--- |
| strtoname(s, p) | s | r x c |
| | p | 1 x 1 |
| | result | r x c |
| strtoname(s) | s | r x c |
| | result | r x c |

### Diagnostics

None.

### Also see

- [M-4] string — String manipulation functions
