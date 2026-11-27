```
// Write CBlock member data to file
CBlock::WriteBlockDataToFile(fout);

// Write CSubsystemInBlock member data to file
strcpy(strPortName, m_strInputPortName);
fout << strPortName << endl;
}
```

# 25.4.6.11 CSubsystemOutBlock::WriteBlockDataToFile()

The CSubsystemOutBlock class' member data consist of only the output port name, "m_strOutputPortName", which is to be written to a file.

+   1. Add a public virtual member function to the CSubsystemOutBlock class with the prototype virtual void CSubsystemOutBlock::WriteBlockDataToFile(ofstream &fout).

+   2. Edit the function as shown to call the base CBlock class' WriteBlockDataToFile() method and to write the CSubsystemOutBlock member data to a file.

```
void CSubsystemOutBlock::WriteBlockDataToFile(ofstream &fout)
{
    char strPortName[L_FILE_IO_STR]; // char array reflecting the output
port name

    //AfxMessageBox("\n CSubsystemOutBlock::WriteBlockDataToFile()\n",
MB_OK, 0);

    // Write CBlock member data to file
    CBlock::WriteBlockDataToFile(fout);

    // Write CSubsystemOutBlock member data to file
    strcpy(strPortName, m_strOutputPortName);
    fout << strPortName << endl;
}
```

# 25.4.6.12 CSumBlock::WriteBlockDataToFile()

The CSumBlock's member data are shown in Table 25.18 and consist of the number of addition and subtraction inputs, "m_iNAddInputs" and "m_iNSubtractInputs", respectively, that are to be written to a file.

+   1. Add a public virtual member function to the CSumBlock class with the prototype virtual void CSumBlock::WriteBlockDataToFile(ofstream &fout).

+   2. Edit the function as shown to call the base CBlock class' WriteBlockDataToFile() method and to write the CSumBlock integer member data to a file.

```
void CSumBlock::WriteBlockDataToFile(ofstream &fout)
{
    //AfxMessageBox("\n CSumBlock::WriteBlockDataToFile()\n", MB_OK, 0);

    // Write CBlock member data to file
    CBlock::WriteBlockDataToFile(fout);

    // Write CSumBlock member data to file
    fout << m_iNAddInputs << endl;
    fout << m_iNSubtractInputs << endl;
}
```