In addition, there is a call to the ConvertDoubleMatrixToString() global function to initialize the CString member variable, "m_strConstValue", using the double matrix.

+   3. Add a global function prototype to the "DiagramEngDoc.h" header file at the "Global Functions" section, of the form int ConvertDoubleMatrixToString(CString &str, double **matrix, int nrows, int ncols).

+   4. Edit the function in the "DiagramEngDoc.cpp" source file as shown to convert the double matrix data to the equivalent string form.

```
int ConvertDoubleMatrixToString(CString &str, double **matrix, int nrows, int ncols)
{
    int i;
    int j;
    CString strTemp;
    //AfxMessageBox("\n ConvertDoubleMatrixToString()\n", MB_OK, 0);
    // Convert double matrix to CString form
    // Init the incoming string
    str.Format("");
    // Matrix content
    for(i=0; i<nrows; i++)
    {
        for(j=0; j<ncols; j++)
        {
            strTemp.Format("*.10f", matrix[i][j]); // convert to
            10 decimal places
            str += strTemp;
        }
        // NOTE: NO '\n' CHARACTER IS PERMITTED HERE, ONLY THE "," END OF
        // LINE, DEMARCATION.
        if (i < (nrows - 1))
        {
            strTemp.Format(",");
            str += strTemp;
        }
    }
    return 0;
}
```

# 25.5.6.2 CDerivativeBlock::ReadBlockDataFromFile()

A CDerivativeBlock is constructed in a similar manner to the CConstantBlock in the ReadSystemModelDataFromFile() function, and its data are read from a file using the ReadBlockDataFromFile() function.

+   1. Add a public virtual member function to the CDerivativeBlock class with the following prototype: virtual void CDerivativeBlock::ReadBlockDataFromFile(ifstream &fin).

+   2. Edit the function as shown to first call the base CBlock class' ReadBlockDataFromFile() function and then read in all the CDerivativeBlock data members.