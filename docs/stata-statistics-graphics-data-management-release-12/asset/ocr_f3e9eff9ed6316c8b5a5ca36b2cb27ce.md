| | | |
|---|---|---|
| **Editing** | | |
| `_fillingmissing()` | `_fillingmissing()` | change matrix to contain missing values |
| `editmissing()` | `editmissing()` | replace missing values in matrix |
| `editvalue()` | `editvalue()` | replace values in matrix |
| `editzero()` | `editzero()` | edit matrix for roundoff error (zeros) |
| | `editzerotol()` | same, absolute tolerance |
| `edittoint()` | `edittoint()` | edit matrix for roundoff error (integers) |
| | `edittointtol()` | same, absolute tolerance |

| | | |
|---|---|---|
| **Permutation vectors** | | |
| `inorder()` | `inorder()` | inverse of permutation vector |
| | `reorder()` | reverse of permutation vector |

| | | |
|---|---|---|
| **Matrices into vectors & vice versa** | | |
| `vec()` | `vec()` | convert matrix into column vector |
| | `vech()` | convert symmetric matrix into column vector |
| | `invech()` | convert column vector into symmetric matrix |
| `rowshape()` | `rowshape()` | reshape matrix to have r rows |
| | `colshape()` | reshape matrix to have c columns |

| | | |
|---|---|---|
| **Associative arrays** | | |
| `asarray()` | `asarray()` | store or retrieve element in array |
| | `asarray_*()` | utility routines |

# ## Description

The above functions manipulate matrices, such as extracting the diagonal and sorting.

# ## Remarks

There is a thin line between manipulation and utility; also see

+   * [M-4] utility Matrix utility functions

# ## Also see

+   * [M-4] intro — Index and guide to functions