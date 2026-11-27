```
fout << m_dFrequency << endl;
fout << m_dPhase << endl;

strcpy(strData, m_strFnType);
fout << strData << endl;

strcpy(strData, m_strUnits);
fout << strData << endl;
}
```

# 25.4.6.9 CSubsystemBlock::WriteBlockDataToFile()

The CSubsystemBlock class' member data at present consist of only the input and output port names, "m_strInputPortName" and "m_strOutputPortName", respectively, as shown in Table 25.15.

+   1. Add a public virtual member function to the CSubsystemBlock class with the prototype virtual void CSubsystemBlock::WriteBlockDataToFile(ofstream &fout).

+   2. Edit the function as shown to call the base CBlock class' WriteBlockDataToFile() method and to write the two CSubsystemBlock data members to a file by first using strcpy().

```
void CSubsystemBlock::WriteBlockDataToFile(ofstream &fout)
{
 char strPortName[L_FILE_IO_STR]; // char array reflecting the input
 and output port names
 //AfxMessageBox("\n CSubsystemBlock::WriteBlockDataToFile()\n",
 MB_OK, 0);
 // Write CBlock member data to file
 CBlock::WriteBlockDataToFile(fout);
 // Write CSubsystemBlock member data to file
 strcpy(strPortName, m_strInputPortName);
 fout << strPortName << endl;
 strcpy(strPortName, m_strOutputPortName);
 fout << strPortName << endl;
}
```

# 25.4.6.10 CSubsystemInBlock::WriteBlockDataToFile()

The CSubsystemInBlock class' member data consist of only the input port name, "m_strInputPortName", which is to be written to a file.

+   1. Add a public virtual member function to the CSubsystemInBlock class with the prototype virtual void CSubsystemInBlock::WriteBlockDataToFile(ofstream &fout).

+   2. Edit the function as shown to call the base CBlock class' WriteBlockDataToFile() method and to write the CSubsystemInBlock member data to a file.

```
void CSubsystemInBlock::WriteBlockDataToFile(ofstream &fout)
{
 char strPortName[L_FILE_IO_STR]; // char array reflecting the input
 port name
 //AfxMessageBox("\n CSubsystemInBlock::WriteBlockDataToFile()\n",
 MB_OK, 0);
```