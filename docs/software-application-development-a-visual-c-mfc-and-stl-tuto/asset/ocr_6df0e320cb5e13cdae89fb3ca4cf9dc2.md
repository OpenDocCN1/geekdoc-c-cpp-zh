Hence, memory needs to be first deallocated and then the size of the vector read in and new memory allocated, in a similar manner to that required for the Constant and Gain blocks.

+   1. Add a public virtual member function to the CIntegratorBlock class with the following prototype: virtual void CIntegratorBlock::ReadBlockDataFromFile (ifstream &fin).

+   2. Edit the function as shown to delete any existing memory, read in the vector length, allocate new memory, read in the vector values, and finally initialize the "m_strICVector" using the double data and the call to ConvertDoubleVectorToString().

```
void CIntegratorBlock::ReadBlockDataFromFile(ifstream &fin)
{
    int i;

    //AfxMessageBox("\n CIntegratorBlock :ReadBlockDataFromFile()\n",
    MB_OK, 0);

    // MEMORY DELETE
    if (m_dICVector != NULL)
    {
        delete [ ] m_dICVector;
    }

    // Reset member vars
    m_dICVector = NULL;
    m_iLength = 0;

    // Read CBlock member data from file
    CBlock::ReadBlockDataFromFile(fin);

    // Read CIntegratorBlock member data from file
    fin >> m_iLength;

    // MEMORY NEW
    m_dICVector = new double[m_iLength];

    // Read in the initial condition vector
    for(i=0; i<m_iLength; i++)
    {
        fin >> m_dICVector[i];
    }

    // Assign the member string using the double data
    ConvertDoubleVectorToString(m_strICVector, m_dICVector, m_iLength);
}
```

The developer will have noticed the call to a new function, ConvertDoubleVectorToString(): this is similar in operation to the matrix conversion function introduced earlier.

+   3. Add a global function prototype to the "DiagramEngDoc.h" header file at the "Global Functions" section, of the form int ConvertDoubleVectorToString(CString &str, double *vec, int length).

+   4. Edit the function in the "DiagramEngDoc.cpp" source file as shown to convert the double vector data to the equivalent string form.