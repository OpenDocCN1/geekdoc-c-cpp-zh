| Code | Description |
| --- | --- |
| -3601 | invalid file handle |
| -3602 | invalid filename |
| -3611 | too many open files |
| -3621 | attempt to write read-only file |
| -3622 | attempt to read write-only file |
| -3623 | attempt to seek append-only file |
| -3698 | file seek error |

File error codes are usually negative, but neither `ferrortext(ec)` nor `fretruncode(ec)` cares whether `ec` is of the positive or negative variety.

# Conformability

```
ferrortext(ec), fretruncode(ec):
    ec: 1 x 1
result: 1 x 1
```

# Diagnostics

`ferrortext(ec)` and `fretruncode(ec)` treat `ec == -1` (end of file) the same as `ec == 612` (unexpected end of file). Code -1 usually is not an error; it just denotes end of file. It is assumed that you will not call `ferrortext()` and `fretruncode()` in such cases. If you do call the functions here, it is assumed that you mean that the end of file was unexpected.

# Also see

+   * [M-5] fopen() — File I/O
+   * [M-4] io — I/O functions