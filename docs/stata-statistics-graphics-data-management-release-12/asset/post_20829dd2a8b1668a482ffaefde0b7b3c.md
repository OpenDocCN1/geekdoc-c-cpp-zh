
panelsubmatrix(V, i, info):
    V:  r x c
    i:  1 x 1,  1 <= i <= rows(info)
    info: K x 2
    result:  t x c,  t = number of obs. in panel

panelsubview(SV, V, i, info):
    input:
        SV:  irrelevant
        V:   r x c
        i:   1 x 1,  1 <= i <= rows(info)
        info: K x 2
        result: t x c,  t = number of obs. in panel
    output:
        SV:  t x c,  t = number of obs. in panel

### Diagnostics

panelsubmatrix(V, i, info) and panelsubview(SV, V, i, info) abort with error if i < 1 or i > rows(info).

panelsetup() can return a 0 x 2 result.

### Also see

[M-4] utility — Matrix utility functions

## [M-5] pathjoin() — File path manipulation

### Syntax

```
string scalar pathjoin(string scalar path1, string scalar path2)
void pathsplit(string scalar path, path1, path2)
string scalar pathbasename(string scalar path)
string scalar pathsuffix(string scalar path)
string scalar pathrmsuffix(string scalar path)
real scalar pathisurl(string scalar path)
real scalar pathisabs(string scalar path)
real scalar pathisciisuffix(string scalar path)
real scalar pathstatasuffix(string scalar path)
string rowvector pathlist(string scalar dirlist)
string rowvector pathlist()
string rowvector pathsubsysdir(string rowvector pathlist)
string rowvector pathsearchlist(string scalar fn)
```

### Description

pathjoin(path1, path2) forms, logically speaking, path1/path2, but does so in the appropriate style. For instance, path1 might be a URL and path2 a Windows dirname\filename, and the two paths will, even so, be joined correctly. All issues of whether path1 ends with a directory separator, path2 begins with one, etc., are handled automatically.

pathsplit(path, path1, path2) performs the inverse operation, removing the last element of the path (which is typically a filename) and storing it in path2 and storing the rest in path1.

pathbasename(path) returns the last element of path.

pathsuffix(path) returns the file suffix, with leading dot, if there is one, and returns "" otherwise. For instance, pathsuffix("this.that.ado") returns ".ado".

pathrmsuffix(path) returns path with the suffix removed, if there was one. For instance, pathrmsuffix("this.that.ado") returns "this.that".

pathisurl(path) returns 1 if path is a URL and 0 otherwise.

pathisabs(path) returns 1 if path is absolute and 0 if relative. c:\this is an absolute path. this\that is a relative path. URLs are considered to be absolute.

pathisciisuffix(path) and pathstatasuffix(path) are more for StataCorp use than anything else. pathisciisuffix() returns 1 if the file is known to be ASCII, based on its file suffix. StataCorp uses this function in Stata's not command to decide whether end-of-line characters, which differ across operating systems, should be modified during downloads. pathstatasuffix() is the function used by Stata's net and update commands to decide whether a file belongs in the official directories. pathstatasuffix("example.ado") is true, but pathstatasuffix("example.do") is false because do-files do not go in system directories.

pathlist(dirlist) returns a row vector, each element of which contains an element of a semicolon-separated path list dirlist. For instance, pathlist("a;b;c") returns ("a", "b", "c").

pathlist() without arguments returns pathlist(c("adopath")), the broken-out elements of the official Stata ado-path.

pathsubsysdir(pathlist) returns pathlist with any elements that are Stata system directories' shorthands, such as UPDATES, PLUS, PERSONAL, substituted with the actual directory names. For instance, the right way to obtain the official directories over which Stata searches for files is pathsubsysdir(pathlist()).

pathsearchlist(jn) returns a row vector. The elements are full paths/filenames specifying all the locations, in order, where Stata would look for jn along the official Stata ado-path.

### Remarks

Using these functions, you are more likely to produce code that works correctly regardless of operating system.

### Conformability

- pathjoin(path1, path2):
- path1: 1 x 1
- path2: 1 x 1
- result: 1 x 1

- pathsplit(path, path1, path2):
- input:
-   path: 1 x 1
- output:
-   path1: 1 x 1
-   path2: 1 x 1

- pathbasename(path), pathsuffix(path), pathrmsuffix(path):
- path: 1 x 1
- result: 1 x 1

- pathisurl(path), pathisabs(path), pathisciisuffix(path), pathstatasuffix(path):
- path: 1 x 1
- result: 1 x 1

- pathlist(dirlist):
- dirlist: 1 x 1 (optional)
- result: 1 x k

- pathsubsysdir(pathlist):
- pathlist: 1 x k
- result: 1 x k

- pathsearchlist(fn):
- fn: 1 x 1
- result: 1 x k

### Diagnostics

All routines abort with error if the path is too long for the operating system; nothing else causes abort with error.

### Also see

- [M-4] io — I/O functions

## [M-5] pinv() — Moore-Penrose pseudoinverse

### Syntax

```
numeric matrix  pinv(numeric matrix A)
numeric matrix  pinv(numeric matrix A, rank)
numeric matrix  pinv(numeric matrix A, rank, real scalar tol)

real scalar     _pinv(numeric matrix A)
real scalar     _pinv(numeric matrix A, real scalar tol)
```

where the type of rank is irrelevant; the rank of A is returned there.

To obtain a generalized inverse of a symmetric matrix with a different normalization, see [M-5] invsym().

### Description

pinv(A) returns the unique Moore–Penrose pseudoinverse of real or complex, symmetric or nonsymmetric, square or nonsquare matrix A.

pinv(A, rank) does the same thing, and it returns in rank the rank of A.

pinv(A, rank, tol) does the same thing, and it allows you to specify the tolerance used to determine the rank of A, which is also used in the calculation of the pseudoinverse. See [M-5] svsolve() and [M-1] tolerance for information on the optional tol argument.

pinv(A) and pinv(A, tol) do the same thing as pinv(), except that A is replaced with its inverse and the rank is returned.

### Remarks

The Moore–Penrose pseudoinverse is also known as the Moore–Penrose inverse and as the generalized inverse. Whatever you call it, the pseudoinverse A* of A satisfies four conditions.

```
A(A*)A = A
(A*)A(A*) = A*
(A(A*))' = A(A*)
((A*)A)' = (A*)A
```

where the transpose operator ' is understood to mean the conjugate transpose when A is complex. Also, if A is of full rank, then $A^* = A^{-1}$

pinv(A) is logically equivalent to svsolve(A, I(rows(A))); see [M-5] svsolve() for details and for use of the optional tol argument.

### Conformability

- pinv(A, rank, tol):
- input:
- A: r x c
- tol: 1 x 1 (optional)
- output:
- rank: 1 x 1 (optional)
- result: c x r

- _pinv(A, tol):
- input:
- A: r x c
- tol: 1 x 1 (optional)
- output:
- result: c x r
- 1 x 1 (containing rank)

### Diagnostics

The inverse returned by these functions is real if A is real and is complex if A is complex.

pinv(A, rank, tol) and _pinv(A, tol) return missing results if A contains missing values.

pinv() and _pinv() also return missing values if the algorithm for computing the SVD, [M-5] svd(), fails to converge. This is a near zero-probability event. Here rank also is returned as missing.

See [M-5] svsolve() and [M-1] tolerance for information on the optional tol argument.

### References

- James, I. 2002. Remarkable Mathematicians: From Euler to von Neumann. Cambridge: Cambridge University Press.

- Moore, E. H. 1920. On the reciprocal of the general algebraic matrix. Bulletin of the American Mathematical Society 26: 394–395.

- Penrose, R. 1955. A generalized inverse for matrices. Mathematical Proceedings of the Cambridge Philosophical Society 51: 406–415.

### Also see

- [M-5] invsym() — Symmetric real matrix inversion
- [M-5] cholinv() — Symmetric, positive-definite matrix inversion
- [M-5] luinv() — Square matrix inversion
- [M-5] qrinv() — Generalized inverse of matrix via QR decomposition
- [M-5] svd() — Singular value decomposition
- [M-5] fullsvd() — Full singular value decomposition
- [M-4] matrix — Matrix functions
- [M-4] solvers — Functions to solve AX=B and to obtain A inverse

Eliakim Hastings Moore (1862–1932) was born in Marietta, Ohio. He studied mathematics and astronomy at Yale and was awarded a Ph.D. for a thesis on n-dimensional geometry. After a year studying in Germany and teaching posts at Northwestern and Yale, he settled at the University of Chicago in 1892. Moore worked on algebra, including fields and groups, the foundations of geometry, and the foundations of analysis, algebraic geometry, number theory, and integral equations. He was an inspiring teacher and a great organizer in American mathematics, playing an important part in the early years of the American Mathematical Society.

Roger Penrose (1931– ) was born in Colchester in England. His father was a statistically minded medical geneticist and his mother was a doctor. Penrose studied mathematics at University College London and Cambridge and published an article on generalized matrix inverses in 1955. He taught and researched at several universities in Great Britain and the United States before being appointed Rouse Ball Professor of Mathematics at Oxford in 1973. Penrose is perhaps best known for papers ranging from cosmology and general relativity (including work with Stephen Hawking) to pure mathematics concerning results on tilings of the plane and for semipopular and wide-ranging books making controversial connections between physics, computers, mind, and consciousness. He was knighted in 1994.
