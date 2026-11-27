
```
for(i=0; i<nrows_B; i++)
{
    GJ_RHS[i] = new double[ncols_GJ_RHS]; // allocate an array of doubles
}
```

```
// Copy B into B_inv
for(i=0; i<nrows_B; i++)
{
    for(j=0; j<ncols_B; j++)
    {
        B_inv[i][j] = B[i][j];
    }
}
```

```
// -- GAUSS-JORDAN ELIMINATION WITH FULL PIVOTING
// B_inv starts off as B (see above assignment.), then is
// overwritten with the inverse B^-1.
// The r.h.s. matrix GJ_RHS is simply a dummy vector
// that is not used.
valid = GaussJordanEliminationFullPivoting(B_inv,
        nrows_B, GJ_RHS, ncols_GJ_RHS);
MatrixMultiply(nrows_A, ncols_A, ncols_B, A, B_inv, R);
```

```
// MEMORY DELETE
for(i=0; i<nrows_B; i++)
{
    delete [] B_inv[i]; // delete the row arrays
}
delete [] B_inv; // delete the array (column vector) holding the row array
for(i=0; i<nrows_B; i++)
{
    delete [] GJ_RHS[i]; // delete the row arrays
}
delete [] GJ_RHS; // delete the array (column vector) holding the row array
}
```

```
else if((ncols_A == nrows_B) && (nrows_B != ncols_B)) // Inner dims equal, B non-square (mult, no divide, no element op.)
{

// MEMORY NEW
nrows_R = nrows_A;
ncols_R = ncols_B;
R = new double *[nrows_R]; // allocate an array of ptrs-to-double
for(i=0; i<nrows_R; i++)
{
    R[i] = new double[ncols_R]; // allocate an array of doubles
}

```

```
if(m_iMultType == 0) // Elemental op.
{
    valid = -3; // dimensionality error
}
```

```
else if(m_iMultType == 1) // Matrix op.
{
    if(sign == "*")
    {
        MatrixMultiply(nrows_A, ncols_A, ncols_B, A, B, R);
    }
    else if(sign == "/")
    {
        valid = -3; // dimensionality error
    }
}
else if(ncols_A != nrows_B) // Matrices can't be multiplied or divided or operated upon
{
    valid = -3; // dimensionality error
}
```

```
// -- ERROR MESSAGES
if(valid == -1)
{
    sMsgTemp.Format("\n WARNING: error in usage of Divide-Multiply block.\n");
    sMsg += sMsgTemp;
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check that the matrix to be inverted is not singular for division operation.\n");
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
}
```

```
else if(valid == -2)
{
    sMsgTemp.Format("\n WARNING: error in usage of Divide-Multiply block.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check that the denominator is not zero for division operation.\n");
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
}
```

```
else if(valid == -3)
{
    sMsgTemp.Format("\n WARNING: error in usage of Divide-Multiply block.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check data dimensionality of all inputs arguments.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check the type of multiplication/division selected: Elemental or Matrix.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check the order of operations (top-down order of ports).\n");
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
}
```

```
if(valid < 0)
{
    valid = -1; // generalized block operational error
}

// -- MEMORY DELETE
// Note! Memory for R is deleted in the calling environment
// CDivideBlock::OperateOnData,
// after re-assignment to "temp_matrix". Hence it should not be
// deleted here.

// Return result: R = A operator B
return R;
}
```

The DivideMultiplyOperation() function is passed the left argument, A, of the operational sequence, A op B, and a pointer-to-CConnection, from which it obtains the right argument, B, through a call to GetSignal() and then GetSignalData(). The divide/multiply operation is assumed to be valid, and hence "valid" is set to one; the other values that are used are "0", "-1", "-2", and "-3", which denote a read/write error, a general operational error including a singular matrix, a divide-by-zero error, and a dimensionality error, respectively. At the end of the function, if "valid" is less than zero, it is assigned the general operational error value, "-1".

Initially a test is made of the dimensions of the input arguments A and B, and the correct case, of those listed in Table 21.2, is executed. Each case, in general, involves the following flow of control: (1) memory is allocated for the resultant matrix R; (2) a test of an elemental (m_MultType == 0) or a matrix (m_MultType == 1) operation is made; and (3) the appropriate multiply (x) or divide (/) operation is pursued through matrix multiplication, Gauss-Jordan elimination with full pivoting, or explicit mathematical operations. If one of the aforementioned errors results, then "valid" is set accordingly and the operation is aborted.

In the testing of the Divide block for operational consistency, the developer must be clear about what in fact is the current form of the input argument A, i.e., a scalar, vector, or matrix. It should be noted that A is the currently evolved to data over the ports thus far (in a top-down sense) and starts as unity on initial entry into the DivideMultiplyOperation() function. The second argument B is the signal data of the connection of the current input port that forms the A op B operation. The four test cases that were used to produce the resultant R are (1) "multiply-multiply" (R = 1 x A x B), (2) "multiply-divide" (R = 1 x A / B), (3) "divide-multiply" (R = (1/A) x B), and (4) "divide-divide" (R = (1/A)/B) (here x denotes generic multiplication, not cross-product), where operations are performed from left to right. For elementary operations, given that the dimensions of the arguments are the same, these cases become Rij = Ai Bj, Rij = Ai Bj-1, Rij = Ai-1 Bj, and Rij = Ai-1 Bj-1, respectively, for i ∈ [1, m] and j ∈ [1, n], where m and n are the equal number of rows and columns, respectively, of the input arguments for matrices. For vector operations, the length of the operands must be consistent. For matrix operations, given consistent dimensions, the cases are R = AB, R = AB-1, R = A-1 B, and R = A-1 B-1, respectively.

## 21.8.3 IMPLEMENTING THE GaussJordanEliminationFullPivoting() FUNCTION

The developer will have noticed the call to GaussJordanEliminationFullPivoting() to perform Gauss-Jordan elimination with full pivoting: this is used to obtain the inverse B-1 of a matrix B in an expression to determine the result R = AB-1 of matrix A divided by matrix B. The code for this, shown in the following, is almost identical to that provided by Press et al. [5]. The only main alteration made to the code of Press et al. was to use an epsilon value to test for essentially zero values on the diagonal, i.e., if |Aii| ∈ [-ε, ε] for ε = 10-8, then the matrix is deemed to be singular, this was used in place of the original test for "Aii = 0". Various other syntactic changes were made for ease of reading. The developer should consult the work of Press et al. [5] for the original version of the code.

Hence, add a new global function prototype for the GaussJordanEliminationFullPivoting() function, to the "DiagramEngDoc.h" header file, where the existing global function prototypes are located, as shown in the code excerpt in the following: void GaussJordanEliminationFullPivoting(double **A, int n, double **B, int m).

```
// Global Functions
CDiagramEngDoc* GetDocumentGlobalFn(void);
double **ConvertStringToDouble(CString string, int &nrows, int &ncols);
char *StripInputString(char *input_str);
int DetermineDataDimsByStrbrk(char *in_str, int &nrows, int &ncols, int &max_row_length);
int DetermineDataDimsByStrtok(char *in_str, int &nrows, int &ncols, int &max_row_length);
int GaussJordanEliminationFullPivoting(double **A, int n, double **B, int m);
double **ConvertStringMatrixToDoubleMatrix(char **str_matrix, int nrows, int ncols);
void MatrixMultiply(int nrowsA, int ncolsA, int ncolsB, double **A, double **B, double **C);
int PrintMatrix(double **M, int nrows, int ncols);
int PrintMatrix(int **M, int nrows, int ncols);
int PrintVector(double *v, int ncols);
int PrintVector(int *v, int ncols);
```

Add the implementation of the GaussJordanEliminationFullPivoting() function to the "DiagramEngDoc.cpp" source file underneath the MatrixMultiply() function and edit the code as shown in the following.

```
int GaussJordanEliminationFullPivoting(double **A, int n, double **B, int m)
{
    // WARNING: THIS MATERIAL FOLLOWS CLOSELY THE WORK OF:
    // Numerical Recipes in C: The Art of Scientific Computing (2nd Ed.),
    // sections 2.0 - 2.1.
    // by W.H. Press, S.A. Teukolsky, W.T. Vetterling and B.P. Flannery.
    // Only minor syntactic changes are made here to the original,
    // e.g. array indexing
    // (0 to n-1 is used here, rather than the original 1 to n).
    /* GaussJordanEliminationFullPivoting() solves the systems of
    equations represented by, e.g.,
    [A]. [x_1, x_2, x_3, Y] = [b_1, b_2, b_3, I]
    where
    A.x_1 = b_1,
    A.x_2 = b_2,
    A.x_3 = b_3,
    and
    A.Y = I
    => Y = A^-1
    A:nxn = input matrix.
    This is overwritten with A^-1.
```
