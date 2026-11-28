
## Stata component/action function call

### Local macro

obtain contents
`contents = st_local("name")`

create/set/replace
`st_local("name", contents)`

delete
`st_local("name", "")`

### Global macro

obtain contents
`contents = st_global("name")`

create/set/replace
`st_global("name", contents)`

delete
`st_global("name", "")`

### Global numeric scalar

obtain contents
`value = st_numscalar("name")`

create/set/replace
`st_numscalar("name", value)`

delete
`st_numscalar("name", J(0,0,.))`

### Global string scalar

obtain contents
`contents = st_strscalar("name")`

create/set/replace
`st_strscalar("name", contents)`

delete
`st_strscalar("name", J(0,0,""))`

### Global matrix

obtain contents
`matrix = st_matrix("name")`
`rowlabel = st_matrixrowstripe("name")`
`collabel = st_matrixcolstripe("name")`

create/set/replace
`st_matrix("name", matrix)`
`st_matrixrowstripe("name", rowlabel)`
`st_matrixcolstripe("name", collabel)`

replace
`st_replacematrix("name", matrix)`

delete
`st_matrix("name", J(0,0,.))`

### Characteristic

obtain contents
`contents = st_global("name [name]")`

create/set/replace
`st_global("name [name]", contents)`

delete
`st_global("name [name]", "")`

| Stata component/action | function call |
|---|---|
| r() results | |
| macro | |
| obtain contents | contents = st_global("r(name)") |
| create/set/replace | st_global("r(name)", contents) |
| numeric scalar | |
| obtain contents | value = st_numscalar("r(name)") |
| create/set/replace | st_numscalar("r(name)", value) |
| matrix | |
| obtain contents | matrix = st_matrix("r(name)")<br>rowlabel = st_matrixrowstripe("r(name)")<br>collabel = st_matrixcolstripe("r(name)") |
| create/set/replace | st_matrix("r(name)", matrix)<br>st_matrixrowstripe("r(name)", rowlabel)<br>st_matrixcolstripe("r(name)", collabel)<br>st_replacematrix("r(name)", matrix) |
| replace | |
| IN ALL CASES | |
| delete | st_global("r(name)", "")<br>st_rclear() |
| to delete all of r() | |
| e() results | same as r() results, but code e(name) and st_eclear() |
| s() results | |
| macro | |
| obtain contents | contents = st_global("s(name)") |
| create/set/replace | st_global("s(name)", contents) |
| delete | st_global("s(name)", "") |
| to delete all of s() | st_sclear() |
| c() results | |
| macro | |
| obtain contents | contents = st_global("c(name)") |
| numeric scalar | |
| obtain contents | value = st_numscalar("c(name)") |

### Conformability

```
st_global(name):
    name:         1 × 1
    result:       1 × 1

st_global(name, contents):
    name:         1 × 1
    contents:     1 × 1
    result:       void

st_global(name, contents, hcat):
    name:         1 × 1
    contents:     1 × 1
    hcat:         1 × 1
    result:       void

st_global hcat(name):
    name:         1 × 1
    result:       1 × 1
```

### Diagnostics

st_global(name) returns "" if the name contained in name is not defined. st_global(name) aborts with error if the name is malformed, such as st_global("invalid name").

st_global(name, contents) aborts with error if the name contained in name is malformed. The maximum length of strings in Mata is significantly longer than in Stata. st_global() truncates what is stored at the appropriate maximum length if that is necessary.

st_global hcat(name) returns "visible" when name is not an e() or r() value and returns "" when name is an e() or r() value that does not exist.

### Reference

Gould. W. W. 2008. Mata Matters: Macros. Stata Journal 8: 401–412.

### Also see

- [M-5] st_rclear() — Clear r(), e(), or s()
- [M-4] stata — Stata interface functions

## [M-5] st_isfmt() — Whether valid %fmt

### Syntax

```
real scalar st_isfmt(string scalar s)
real scalar st_isnumfmt(string scalar s)
real scalar st_istrfmt(string scalar s)
```

### Description

st_isfmt() returns 1 if s contains a valid Stata %fmt and 0 otherwise.
st_isnumfmt() returns 1 if s contains a valid Stata numeric %fmt and 0 otherwise.
st_istrfmt() returns 1 if s contains a valid Stata string %fmt and 0 otherwise.

### Conformability

st_isfmt(s), st_isnumfmt(s), st_istrfmt(s):

s: 1 × 1
result: 1 × 1

### Diagnostics

st_isfmt(), st_isnumfmt(), and st_istrfmt() abort with error if s is a view.

### Also see

- [M-4] stata — Stata interface functions

## [M-5] st_isname() — Whether valid Stata name

### Syntax

```
real scalar st_isname(string scalar s)
real scalar st_ismname(string scalar s)
```

### Description

st_isname(s) returns 1 if s contains a valid Stata name and 0 otherwise.
st_ismname(s) returns 1 if s contains a valid Stata local-macro name and 0 otherwise.

### Conformability

```
st_isname(s), st_ismname(s):
s: 1 × 1
result: 1 × 1
```

### Diagnostics

st_isname(s) aborts with error if s is a view (but st_ismname() does not).

### Also see

- [M-4] stata — Stata interface functions

## [M-5] st_local() — Obtain strings from and put strings into Stata macros

### Syntax

```
string scalar st_local(string scalar name)

void st_local(string scalar name, string scalar contents)
```

Note: st_local(name, "") deletes.

### Description

st_local(name) returns the contents of the specified local macro.

st_local(name, contents) sets or resets the contents of the specified local macro. If the macro did not previously exist, a new macro is created. If it did previously exist, the new contents replace the old.

### Remarks

See [M-5] st_global() and [M-5] st_rclear().

### Conformability

| | |
|---|---|
| st_local(name): | |
| name: | 1 × 1 |
| result: | 1 × 1 |
| st_local(name, contents): | |
| name: | 1 × 1 |
| contents: | 1 × 1 |
| result: | void |

### Diagnostics

st_local(name) returns "" if the name contained in name is not defined. st_local(name) aborts with error if the name is malformed.

st_local(name, contents) aborts with error if the name contained in name is malformed.

### Reference

Gould, W. W. 2008. Mata Matters: Macros. Stata Journal 8: 401–412.

### Also see

- [M-4] stata — Stata interface functions

## [M-5] st_macroexpand() — Expand Stata macros in string

### Syntax

```
string scalar  st_macroexpand(string scalar s)
real scalar   _st_macroexpand(S, string scalar s)
```

Note: the type of `S` does not matter; it is replaced and becomes a string scalar.

### Description

`st_macroexpand(s)` returns `s` with any quoted or dollar sign–prefixed macros expanded.

`_st_macroexpand(S, s)` places in `S` the contents of `s` with any quoted or dollar sign–prefixed macros expanded and returns a Stata return code (it returns 0 if all went well).

### Remarks

Be careful coding string literals containing quoted or prefixed macros because macros are also expanded at compile time. For instance, consider

`s = st_macroexpand("regress 'varlist'")`

'varlist' will be substituted with its value at compile time. What you probably want is

`s = st_macroexpand("regress " + "'" + "varlist" + "'")`

### Conformability

st_macroexpand(s):

  s:      1 × 1
  result:  1 × 1

_st_macroexpand(S, s):

  input:
    s:      1 × 1
  output:
    S:      1 × 1
    result:  1 × 1

### Diagnostics

`st_macroexpand(s)` aborts with error if `s` is too long (exceedingly unlikely) or if macro expansion fails (also unlikely).

`_st_macroexpand(S, s)` aborts with error if `s` is too long.

### Also see

- [M-4] `stata` — Stata interface functions

## [M-5] st_matrix() — Obtain and put Stata matrices

### Syntax

```
real matrix    st_matrix(string scalar name)
string matrix  st_matrixrowstripe(string scalar name)
string matrix  st_matrixcolstripe(string scalar name)

void           st_matrix(string scalar name, real matrix X)
void           st_matrix(string scalar name, real matrix X, string scalar hcat)
void           st_matrixrowstripe(string scalar name, string matrix s)
void           st_matrixcolstripe(string scalar name, string matrix s)

void           st_replacematrix(string scalar name, real matrix X)

string scalar  st_matrix_hcat(name)
```

### where

- 1. All functions allow _name_ to be
  - a. global matrix name such as "my matrix",
  - b. r() matrix such as "r(Z)", or
  - c. e() matrix such as "e(V)".

- 2. st_matrix(name) returns the contents of the specified Stata matrix. It returns J(0,0,.) if the matrix does not exist.

- 3. st_matrix(name, X) sets or resets the contents of the specified Stata matrix. Row and column stripes are set to the default r1, r2, ..., and c1, c2, ....

- 4. st_replacematrix(name, X) is an alternative way to replace existing Stata matrices. The number of rows and columns of X must match the Stata matrix being replaced, and in return, the row and column stripes are not replaced.

- 5. st_matrix(name, X) deletes the specified Stata matrix if value==J(0,0,.) (if value is 0 × 0).

- 6. Neither st_matrix() nor st_replacematrix() can be used to set, replace, or delete special Stata e() matrices e(b), e(V), or e(Cns). Only Stata commands ereturn post and ereturn repost can be used to set these special matrices; see [P] ereturn. Also see [M-5] stata() for executing Stata commands from Mata.

- 7. st_matrix(name, X, hcat) sets or resets the specified Stata matrix and sets the hidden or historical status when setting a Stata e() or r() matrix. Allowed hcat values are "visible",
