# # Opening and closing files

# ## Functions

```
fopen(string scalar fn, string scalar mode)
_fopen(string scalar fn, string scalar mode)
fopen(string scalar fn, string scalar mode, real scalar public)
_fopen(string scalar fn, string scalar mode, real scalar public)
```

open a file. The file may be on a local disk, a network disk, or even on the web (such as http://www.stata.com/index.html). fn specifies the filename, and mode specifies how the file is to be opened:

| mode | Meaning |
|---|---|
| "r" | Open for reading; file must exist and be readable. File may be "http://..." file. File will be positioned at the beginning. |
| "w" | Open for writing; file must not exist and the directory be writable. File may not be "http://..." file. File will be positioned at the beginning. |
| "rw" | Open for reading and writing; file must either exist and be writable or not exist and directory be writable. File may not be "http://..." file. File will be positioned at the beginning (new file) or at the end (existing file). |
| "a" | Open for appending; file must either exist and be writable or not exist and directory be writable. File may not be "http://..." file. File will be positioned at the end. |

Other values for mode cause fopen() and _fopen() to abort with an invalid-mode error.

Optional third argument public specifies whether the file, if it is being created, should be given permissions so that everyone can read it, or if it instead should be given the normal permissions. Not specifying public, or specifying public as 0, gives the file the normal permissions. Specifying public as nonzero makes the file publicly readable. public is relevant only when the file is being created, that is, is being opened "w", or being opened "rw" and not previously existing.

fopen() returns a file handle; the file is opened or execution is aborted.

_fopen() returns a file handle or returns a negative number. If a negative number is returned, the file is not open, and the number indicates the reason. For _fopen(), there are a few likely possibilities