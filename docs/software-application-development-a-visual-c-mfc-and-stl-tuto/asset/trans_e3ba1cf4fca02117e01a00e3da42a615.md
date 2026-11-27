

```cpp
// MEMORY NEW
nrows_R = nrows_B;
ncols_R = ncols_B;
R = new double *[nrows_R]; // allocate an array of ptrs-to-double
for(i=0; i<nrows_R; i++)
{
    R[i] = new double[ncols_R]; // allocate an array of doubles
}
a = A[0][0];
if(m_iMultType == 0) // Elemental op.
{
    if(sign == "*")
    {
        MatrixMultiply(nrows_A, ncols_A, ncols_B, A, B, R);
        // (1x1)*(1xn) = (1xn). A is a scalar
    }
    else if(sign == "/")
    {
        for(i=0; i<ncols_R; i++)
        {
            if(B[0][i] != 0)
            {
                R[0][i] = a/B[0][i];
            }
            else
            {
                valid = -2; // divide by zero error
                break;
            }
        }
    }
}
else if(m_iMultType == 1) // Matrix op.
{
    if(sign == "*")
    {
        MatrixMultiply(nrows_A, ncols_A, ncols_B, A, B, R);
        // (1x1)*(1xn) = (1xn)
    }
    else if(sign == "/")
    {
        valid = -3; // dimensionality error (can't divide by a row vector)
    }
}
else if((nrows_A == 1) && (ncols_A == 1) && (nrows_B > 1) && (ncols_B == 1)) // A = scalar, B = col vec
{
    // MEMORY NEW
    nrows_R = nrows_B;
    ncols_R = ncols_B;
    R = new double *[nrows_R]; // allocate an array of ptrs-to-double
    for(i=0; i<nrows_R; i++)
    {
        R[i] = new double[ncols_R]; // allocate an array of doubles
    }

    a = A[0][0];

    if(m_iMultType == 0)        // Elemental op.
    {
        if(sign == "*")
        {
            MatrixMultiply(nrows_B, ncols_B, ncols_A, B, A, R);
            // (nx1)*(1x1) = (nx1), A is a scalar
        }
        else if(sign == "/")
        {
            for(i=0; i<nrows_R; i++)
            {
                if(B[i][0] != 0)
                {
                    R[i][0] = a/B[i][0];
                }
                else
                {
                    valid = -2;   // divide by zero error
                    break;
                }
            }
        }
    }
    else if(m_iMultType == 1)   // Matrix op.
    {
        if(sign == "*")
        {
            MatrixMultiply(nrows_B, ncols_B, ncols_A, B, A, R);
            // (nx1)*(1x1) = (nx1), A is a scalar
        }
        else if(sign == "/")
        {
            valid = -3;   // dimensionality error (can't divide by a col vector)
        }
    }
    else if((nrows_A == 1) && (ncols_A > 1) && (nrows_B == 1) && (ncols_B == 1))    // A = row vec, B = scalar
    {
        // MEMORY NEW
        nrows_R = nrows_A;
        ncols_R = ncols_A;
        R = new double *[nrows_R];    // allocate an array of ptrs-to-double
        for(i=0; i<nrows_R; i++)
        {
            R[i] = new double[ncols_R]; // allocate an array of doubles
        }

        b = B[0][0];
        // Elemental and Matrix operations are the same for: vector op.
        scalar (in that order)
        if(sign == "**")
        {
            MatrixMultiply(nrows_B, ncols_B, ncols_A, B, A, R);
            // (1x1)*(1xn) = (1xn), B is a scalar
        }
        else if(sign == "/*")
        {
            for(i=0; i<ncols_R; i++)
            {
                if(b != 0)
                {
                    R[0][i] = A[0][i]/b;
                }
                else
                {
                    valid = -2; // divide by zero error
                    break;
                }
            }
        }
    }
    else if ((nrows_A > 1) && (ncols_A == 1) && (nrows_B == 1) && (ncols_B == 1)) // A = col vec, B = scalar
    {
        // MEMORY NEW
        nrows_R = nrows_A;
        ncols_R = ncols_A;
        R = new double *[nrows_R]; // allocate an array of ptrs-to-double
        for(i=0; i<nrows_R; i++)
        {
            R[i] = new double[ncols_R]; // allocate an array of doubles
        }
        b = B[0][0];
        // Elemental and Matrix operations are the same for: vector op.
        scalar (in that order)
        if(sign == "**")
        {
            MatrixMultiply(nrows_A, ncols_A, ncols_B, A, B, R);
            // (nx1)*(1x1) = (nx1), B is a scalar
        }
        else if(sign == "/*")
        {
            for(i=0; i<nrows_R; i++)
            {
                if(b != 0)
                {
                    R[i][0] = A[i][0]/b;
                }
                else
                {
                    valid = -2; // divide by zero error
                    break;
                }
            }
        }
    }
}
// -- A IS A SCALAR AND B IS A MATRIX OR VICE VERSA ----------------
// if ((nrows_A == 1) && (ncols_A == 1) && (nrows_B > 1) && (ncols_B > 1)) // A = scalar, B = matrix
{
    // MEMORY NEW
    nrows_R = nrows_B;
    ncols_R = ncols_B;
    R = new double *[nrows_R]; // allocate an array of ptrs-to-double
    for(i=0; i<nrows_R; i++)
    {
        R[i] = new double[ncols_R]; // allocate an array of doubles
    }
    a = A[0][0];
    if(m_iMultType == 0) // Elemental op.
    {
        if(sign == "*")
        {
            for(i=0; i<nrows_R; i++)
            {
                for(j=0; j<ncols_R; j++)
                {
                    R[i][j] = a*B[i][j];
                }
            }
        }
        else if(sign == "/")
        {
            for(i=0; i<nrows_R; i++)
            {
                for(j=0; j<ncols_R; j++)
                {
                    if(B[i][j] != 0)
                    {
                        R[i][j] = a/B[i][j];
                    }
                    else
                    {
                        valid = -2; // divide by zero error
                        break;
                    }
                }
                if(valid == -2)
                {
                    break;
                }
            }
        }
    }
    else if(m_iMultType == 1) // Matrix op.
    {
        if(sign == "*")
        {
            for(i=0; i<nrows_R; i++)
            {
                for(j=0; j<ncols_R; j++)
                {
                    R[i][j] = a*B[i][j];
                }
            }
        }
        else if(sign == "/")
        {
            if(nrows_B == ncols_B) // if B is a square matrix
            {
                // MEMORY NEW
                // Inverse matrix B_inv = B^-1
                B_inv = new double *[nrows_B]; // allocate an array of ptrs-to-double
                for(i=0; i<nrows_B; i++)
                {
                    B_inv[i] = new double[ncols_B]; // allocate an array of doubles
                }

                // GAUSS-JORDAN ELIMINATION R.H.S. MATRIX (dummy vector here since there is no equation solution required.)
                GJ_RHS = new double *[nrows_B]; // allocate an array of ptrs-to-double
                for(i=0; i<nrows_B; i++)
                {
                    GJ_RHS[i] = new double[ncols_GJ_RHS]; // allocate an array of doubles
                }

                // Copy B into B_inv
                for(i=0; i<nrows_B; i++)
                {
                    for(j=0; j<ncols_B; j++)
                    {
                        B_inv[i][j] = B[i][j];
                    }
                }
            }
            else
            {
                valid = -3; // dimensionality error
            }

            // - GAUSS-JORDAN ELIMINATION WITH FULL PIVOTING
            // B_inv starts off as B (see above assignment.), then is overwritten with the inverse B^-1.
            // The r.h.s. matrix GJ_RHS is simply a dummy vector that is not used.
            valid = GaussJordanEliminationFullPivoting(B_inv, nrows_B, GJ_RHS, ncols_GJ_RHS);

            for(i=0; i<nrows_R; i++)
            {
                for(j=0; j<ncols_R; j++)
                {
                    R[i][j] = a*B_inv[i][j]; // a/B = a*B_inv
                }
            }
        }
    }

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

else if((nrows_A > 1) && (ncols_A > 1) && (nrows_B == 1) && (ncols_B == 1)) // A = matrix, B = scalar
{
    // MEMORY NEW
    nrows_R = nrows_A;
    ncols_R = ncols_A;
    R = new double *[nrows_R]; // allocate an array of ptrs-to-double
    for(i=0; i<nrows_R; i++)
    {
        R[i] = new double[ncols_R]; // allocate an array of doubles
    }
    b = B[0][0];

    // Elemental and matrix operations are the same for the order A op. B, where A is a matrix and B a scalar.

    if(sign == "**")
    {
        for(i=0; i<nrows_R; i++)
        {
            for(j=0; j<ncols_R; j++)
            {
                R[i][j] = b*A[i][j];
            }
        }
    }
    else if(sign == "/*")
    {
        if(b != 0)
        {
            for(i=0; i<nrows_R; i++)
            {
                for(j=0; j<ncols_R; j++)
                {
                    R[i][j] = A[i][j]/b;
                }
            }
        }
        else
        {
            valid = -2;    // divide by zero error
        }
    }
}

// -- A AND B ARE VECTORS
else if((nrows_A == 1) && (ncols_A > 1) && (nrows_B == nrows_A) && (ncols_B == ncols_A))    // A and B are row vecs of the same length
{
    // MEMORY NEW
    nrows_R = nrows_A;
    ncols_R = ncols_A;
    R = new double *[nrows_R];    // allocate an array of ptrs-to-double
    for(i=0; i<nrows_R; i++)
    {
        R[i] = new double[ncols_R];// allocate an array of doubles
    }

    if(m_iMultType == 0)    // Elemental op.
    {
        if(sign == "*")
        {
            for(i=0; i<ncols_R; i++)
            {
                R[0][i] = A[0][i]*B[0][i];
            }
        }
        else if(sign == "/")
        {
            for(i=0; i<ncols_R; i++)
            {
                if(B[0][i] != 0)
                {
                    R[0][i] = A[0][i]/B[0][i];
                }
                else
                {
                    valid = -2;    // divide by zero error
                    break;
                }
            }
        }
    }
    else if(m_iMultType == 1)    // Matrix op.
```

