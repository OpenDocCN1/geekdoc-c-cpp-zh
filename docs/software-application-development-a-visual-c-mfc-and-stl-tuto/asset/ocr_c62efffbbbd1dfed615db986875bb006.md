```
// Assign NULL indicating that something is wrong
ICVector = NULL;
}
// MEMORY DELETE
// Delete the input data matrix whose memory was allocated in
ConvertStringMatrixToDoubleMatrix();
// Note: if matrix = NULL, then fn already returns NULL and hence
memory not deleted as expected.
for(i=0; i<m_nRows; i++)
{
    delete [] matrix[i];
}
delete [] matrix;
return ICVector;
}
```

The ConvertStringToDoubleVector() function is required since the initial condition vector is to be recorded as a vector and not as a matrix. However, a call to ConvertStringToDouble() is initially made to obtain the input string conversion in matrix form: if the matrix is NULL, then the function returns NULL and no memory is erroneously deallocated. If the matrix contains valid entries, then the size of the matrix is checked to determine whether it is a vector or not, and if so, the matrix entries are assigned to the vector; if not, a warning message is displayed and “ICVector = NULL” is returned.

Augment the CIntegratorBlock destructor to delete the memory allocated for the “m_dICVector” array as shown in the following. Memory will not be erroneously deallocated if the ICVector could not be constructed properly resulting in it being NULL.

```
CIntegratorBlock::~CIntegratorBlock(void)
// Delete the initial condition vector whose memory was allocated in
ConvertStringToDoubleVector()
if (m_dICVector != NULL)
{
    delete [] m_dICVector;
    m_dICVector = NULL;
}
}
```

Augment the CIntegratorBlock constructor to set the member variable, “m_dICVector”, given the CString value, “m_strICVector”, defined earlier. This is done so that the block has a default starting value.

```
CIntegratorBlock::CIntegratorBlock(CSysystemModel *pParentSystemModel,
    CPoint blk_posn, EBlockShape e_blk_shape):
CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
    // Initialize m_dICVector to have the default numerical value of the
    // CString arg. (a non-NULL value).
    // If an Integrator block were to be deleted, then memory would be
    // deleted correctly.
    m_dICVector = ConvertStringToDoubleVector(m_strICVector, m_iNrows,
        m_iNcols);
}
```