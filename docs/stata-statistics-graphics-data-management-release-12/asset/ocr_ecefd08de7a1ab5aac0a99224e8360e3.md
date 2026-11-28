# [M-5] bufio() — Buffered (binary) I/O

# Syntax

```
colvector C = bufio()

real scalar bufbyteorder(C)
void bufbyteorder(C, real scalar byteorder)
real scalar bufmissingvalue(C)
void bufmissingvalue(C, real scalar version)

void bufput(C, B, offset, bfmt, X)

scalar bufget(C, B, offset, bfmt)
rowvector bufget(C, B, offset, bfmt, c)
matrix bufget(C, B, offset, bfmt, r, c)

void fbufput(C, fh, bfmt, X)

scalar fbufget(C, fh, bfmt)
rowvector fbufget(C, fh, bfmt, c)
matrix fbufget(C, fh, bfmt, r, c)

real scalar bufbfmtlen(string scalar bfmt)
real scalar bufbfmtisnum(string scalar bfmt)
```

+   where
+   
+   C: colvector returned by bufio()
+   
+   B: string scalar (buffer)
+   offset: real scalar (buffer position, starts at 0)
+   
+   fh: file handle returned by fopen()
+   
+   bfmt: string scalar (binary format: see below)
+   
+   r: string scalar
+   c: string scalar
+   
+   X: value to be written: see Remarks