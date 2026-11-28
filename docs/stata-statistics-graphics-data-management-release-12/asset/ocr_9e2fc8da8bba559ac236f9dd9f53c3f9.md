# [M-5] fileexists() -- Whether file exists

# Syntax

```
real scalar fileexists(string scalar fn)
```

# Description

fileexists(fn) returns 1 if file fn exists and is readable and returns 0 otherwise.

# Conformability

```
fileexists(fn):
   fn:      1 x 1
   result:  1 x 1
```

# Diagnostics

None.

# Also see

[M-4] io -- I/O functions