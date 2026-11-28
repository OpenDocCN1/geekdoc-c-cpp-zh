# Conformability

```
st_global(name):
    name:         1 x 1
    result:       1 x 1

st_global(name, contents):
    name:         1 x 1
    contents:     1 x 1
    result:       void

st_global(name, contents, hcat):
    name:         1 x 1
    contents:     1 x 1
    hcat:         1 x 1
    result:       void

st_global hcat(name):
    name:         1 x 1
    result:       1 x 1
```

# Diagnostics

st_global(name) returns "" if the name contained in name is not defined. st_global(name) aborts with error if the name is malformed, such as st_global("invalid name").

st_global(name, contents) aborts with error if the name contained in name is malformed. The maximum length of strings in Mata is significantly longer than in Stata. st_global() truncates what is stored at the appropriate maximum length if that is necessary.

st_global hcat(name) returns "visible" when name is not an e() or r() value and returns "" when name is an e() or r() value that does not exist.

# Reference

Gould. W. W. 2008. Mata Matters: Macros. Stata Journal 8: 401–412.

# Also see

+   [M-5] st_rclear() — Clear r(), e(), or s()

+   [M-4] stata — Stata interface functions