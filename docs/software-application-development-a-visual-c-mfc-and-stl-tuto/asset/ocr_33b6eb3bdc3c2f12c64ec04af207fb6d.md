```
sMsg += sMsgTemp;
sMsgTemp.Format("Aborting file i/o.\n");
sMsg += sMsgTemp;
nType = MB_OK | MB_ICONSTOP;
AfxMessageBox(sMsg, nType, nHelp);
// Close the outfile stream and clear fail flag
fout.close();
fout.clear(); // clears fail flag setting from previous file io.
return;
}
```

```
// SET PRECISION FOR OUTPUT FILE STREAM
// Note: a double has an approx precision of 15 signif. digits and a
// range of 10^-308 to 10^+308.
if(set_prec)
{
    fout.setf(ios::scientific, ios::floatfield); // floatfield
    format: scientific (ios::scientific), fixed (ios::fixed)
    fout.precision(FILE_IO_PRECISION); // file i/o precision
}
// Call the CSystemModel fn to start the writing of data to a file.
GetSystemModel().WriteSystemModelDataToFile(fout);
// Document has been saved
SetModifiedFlag(FALSE);
// Close the outfile stream and clear fail flag
fout.close();
fout.clear(); // clears fail flag setting from previous file i/o.
}
```

The developer will notice that if the output file already exists and the (incoming) "display" variable is nonzero, a MessageBox() call is made to inform the user and to determine whether the existing file should be overwritten, as shown in Figure 25.7; and if so, the WriteSystemModelDataToFile() function is called, and if not, the function simply returns. The "display" variable is "0" or "1" if the calling function is OnFileSave() or OnFileSaveAs(), respectively.

In addition, prior to the WriteSystemModelDataToFile() call being made, the precision of the output stream is using setf() and precision(): the former has the "floatfield" format set to "scientific" rather than "fixed", and the precision is set using the constant integer "FILE_IO_PRECISION". Hence, add a constant integer to the "Block.h" header file, as shown in bold in the following code excerpt, defining the precision to be 20; the ellipsis, "...", denotes omitted code for brevity.

![](bbox=[0.3, 0.79, 0.7, 0.9])

FIGURE 25.7 MessageBox dialog window used to check the overwriting of an existing file.