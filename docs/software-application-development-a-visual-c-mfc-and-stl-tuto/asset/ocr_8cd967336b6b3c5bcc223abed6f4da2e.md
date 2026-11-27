# 25.4.6.3 CDivideBlock::WriteBlockDataToFile()

The Divide block has member variables that record the number of multiplication and division input ports, denoted by "m_iNDivideInputs" and "m_iNMultiplyInputs", respectively. The type of multiplication or division recorded in "m_iMultType" may be elemental- or matrix-based. Hence, all three data members need to be recorded. The port name reflects the port sign, equivalently the mathematical operator, which is already handled by the CPort::WritePortDataToFile() function.

+   1. Add a public virtual member function to the CDivideBlock class with the prototype virtual void CDivideBlock::WriteBlockDataToFile(ofstream &fout).

+   2. Edit the function as shown to first call the base CBlock class' WriteBlockDataToFile() method and then to write the CDivideBlock member data to a file.

```
void CDivideBlock::WriteBlockDataToFile(ofstream &fout)
{
    //AfxMessageBox("\n CDivideBlock::WriteBlockDataToFile()\n",
    MB_OK, 0);

    // Write CBlock member data to file
    CBlock::WriteBlockDataToFile(fout);

    // Write CDivideBlock member data to file.
    fout << m_iNDivideInputs << endl;
    fout << m_iNMultiplyInputs << endl;
    fout << m_iMultType << endl;
}
```

# 25.4.6.4 CGainBlock::WriteBlockDataToFile()

The CGainBlock class' data members to be written to a file are shown in Table 25.10, i.e., the number of rows, "m_iNrows", and columns, "m_iNcols", of data and the data matrix, "m_dConstMatrix", itself as well as the type of gain, "m_iGainType", i.e., the order of the gain operation.

+   1. Add a public virtual member function to the CGainBlock class with the prototype virtual void CGainBlock::WriteBlockDataToFile(ofstream &fout).

+   2. Edit the function as shown to call the base CBlock class WriteBlockDataToFile() function before writing the CGainBlock member data to a file.

```
void CGainBlock::WriteBlockDataToFile(ofstream &fout)
{
    int i;
    int j;

    //AfxMessageBox("\n CGainBlock::WriteBlockDataToFile()\n",
    MB_OK, 0);

    // Write CBlock member data to file
    CBlock::WriteBlockDataToFile(fout);

    // Write CGainBlock member data to file.
    fout << m_iGainType << endl;
    fout << m_iNrows << endl;
    fout << m_iNcols << endl;}
```