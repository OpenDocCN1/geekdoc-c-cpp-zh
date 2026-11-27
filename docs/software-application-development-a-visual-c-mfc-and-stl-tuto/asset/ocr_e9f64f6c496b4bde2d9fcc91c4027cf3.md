```
else
{
    sMsgTemp.Format( "\n CTransferFnBlock::ConvertStringToDouble
    Vector( )\n" );
    sMsg += sMsgTemp;
    sMsgTemp.Format( "\n Dimensions of coefficient vector are that of
    a matrix\n" );
    sMsg += sMsgTemp;
    sMsgTemp.Format( "\n nrows = %d, ncols = %d\n, nrows, ncols );
    sMsg += sMsgTemp;
    sMsgTemp.Format( "\n Re-enter coefficient vector.\n" );
    AfxMessageBox( sMsg, nType, nIDhelp );
    // Assign NULL indicating that something is wrong
    coeff_vector = NULL;
}
```

```
// MEMORY DELETE
// Delete the input data matrix whose memory was allocated in
ConvertStringToMatrixToDoubleMatrix()
// Note: if matrix = NULL, then fn already returns NULL and hence
memory not deleted as expected.
for(i=0; i<nrows; i++)
{
    delete [] matrix[i];
}
delete [] matrix;
return coeff_vector;
}
```

The ConvertStringToDoubleVector() function operates in a similar manner to that described earlier for the CIntegrator class. It differs in the function prototype, where only the length argument is a member variable as the number of rows and columns is not required, and a coefficient vector, “coeff_vector”, is returned and subsequently assigned to either the numerator or denominator coefficient vector “m_dNumerVector” or “m_dDenomVector”, respectively.

Augment the CTransferFnBlock destructor to delete the memory allocated for the “m_dNumerVector” and “m_dDenomVector” arrays as shown in the following. Memory will not be erroneously deallocated if either of the vectors could not be constructed properly resulting in their value being NULL.

```
CTransferFnBlock::~CTransferFnBlock(void)
{
    // Delete the coefficient vector whose memory was allocated in
    ConvertStringToDoubleVector()
    if (m_dNumerVector != NULL)
    {
        delete [] m_dNumerVector;
        m_dNumerVector = NULL;
    }
    if (m_dDenomVector != NULL)
    {
        delete [] m_dDenomVector;
        m_dDenomVector = NULL;
    }
}
```