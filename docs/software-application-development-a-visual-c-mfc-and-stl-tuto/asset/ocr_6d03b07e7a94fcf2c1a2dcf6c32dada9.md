```
{
fout.open(strFilePath, ios::out); // open file in
output mode
}
else if(btnSel == IDNO)
{
sMsg.Format("");
sMsg.Format("\n Aborting writing model data to file. \n");
nType = MB_OK | MB_ICONSTOP;
//AfxMessageBox(sMsg, nType, nIDhelp);
fin.close();
fin.clear();
return;
}
fin.close();
fin.close();
```

```
// CHECK IF FILE OPEN
if(!fout) // if(!false) then execute
{
sMsg.Format("");
sMsg.Temp.Format("\n COutputBlockDialog::OnOutputBlkDlgBtnSave
Data()\n");
sMsg += sMsgTemp;
sMsgTemp.Format("\n Unable to open file: %s\n", strFilePath);
sMsg += sMsgTemp;
sMsgTemp.Format("Aborting file I/O.\n");
sMsg += sMsgTemp;
nType = MB_OK | MB_ICONSTOP;
AfxMessageBox(sMsg, nType, nIDhelp);
// Close the outfile stream and clear fail flag
fout.close();
fout.clear(); // clears fail flag setting from previous
file io.
return;
}
```

```
// CALL THE COutputBlock FN TO WRITE THE NUMERICAL DATA TO A FILE
m_pOutputBlk->WriteNumericalOutputDataToFile(fout);
```

```
// Close the outfile stream and clear fail flag
fout.close();
fout.clear(); // clears fail flag setting from previous
file io.
// DiagramEng (end)
}
```

The OnOutputBlkDlgBtnSaveData() method is similar to the conjunction of the OnFileSaveAs() and WriteDiagramEngDataToFile() methods of the CDiagramEngDoc class. The developer will notice that a call is made to WriteNumericalOutputDataToFile(), to write the numerical data to an output file using the reference-like pointer-to-CBlock variable, "m_pOutputBlk", of the COutputBlock class, passing the output file stream object, "fout", as an argument.