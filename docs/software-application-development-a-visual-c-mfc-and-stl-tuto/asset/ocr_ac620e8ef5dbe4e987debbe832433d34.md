```
// Convert the input string into a double vector
m_dICVector = ConvertStringToDoubleVector( m_strICVector,
    m_iNrows, m_iNcols );
//PrintVector( m_dICVector, m_iLength );

// Check validity of input
if ( m_dICVector == NULL )
{
    sMsgTemp.Format( "\n WARNING!: Incorrect initial condition
vector input. \n" );
    sMsg += sMsgTemp;
    sMsgTemp.Format( "\n Please enter numerical vector data. \n" );
    sMsg += sMsgTemp;
    AfxMessageBox( sMsg, nType, nIDHelp );
    sMsg.Format( "" ); // reset the msg since within a while loop
}
else
{
    input = 1;
}
}
```

The BlockDlgWndParameterInput() function is simply augmented with the call to ConvertStringToDoubleVector(), passing in the dialog window-based input CString argument to be converted to a vector of double values. If there is an error in the conversion, a NULL pointer is returned.

Now add a new public member function to the CIntegratorBlock class with the following prototype, double *ConvertStringToDoubleVector(CString string, int &nrows, int &ncols), and edit this function as shown in the following.

```
double *CIntegratorBlock::ConvertStringToDoubleVector(CString string, int
&nrows, int &ncols)
{
    int i;
    double *ICVector = NULL; // temporary initial condition vector
    double **matrix = NULL; // matrix returned by
    ConvertStringToDouble();
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.

    //sMsgTemp.Format ("\n ConvertStringToDoubleVector() \n");
    //sMsg += sMsgTemp;
    //AfxMessageBox(sMsg, nType, nIDHelp);

    // Convert the input string into a double matrix
    matrix = ConvertStringToDouble(string, nrows, ncols);

    // Check if matrix is NULL
    if(matrix == NULL)
    {
        return NULL;
    }

    // Assign the dimensions of the vector to the member vars.
    m_iNrows = nrows;
    m_iNcols = ncols;
```