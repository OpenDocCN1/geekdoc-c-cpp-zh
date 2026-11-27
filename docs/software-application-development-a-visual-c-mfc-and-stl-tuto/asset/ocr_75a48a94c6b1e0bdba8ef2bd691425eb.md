```
CString sMsg; // string to be displayed
CString sMsgTemp; // temp msg.
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.
// Record the number of unique tours
//nTours++;
// Check tour vector for repeated entries (implying a node-to-node
// loop)
n_repeats = CheckRepeatedEntries(tour_vec, ncols);
// Notify method of tour termination
sMsgTemp.Format("\n SaveTourVector\n");
sMsg += sMsgTemp;
if (n_repeats == 0)
{
m_inSourceOutputTours++;
sMsgTemp.Format(" tour_vec that would be saved (output\n");
block:\n");
}
else if (n_repeats > 0)
{
m_inSourceLoopTours++; // record the number of source-to-loop
tours
sMsgTemp.Format(" tour_vec that would be saved (loop):\n");
}
sMsg += sMsgTemp;
AfxMessageBox(sMsg, nType, nIDhelp);
PrintVector(tour_vec, ncols);
return;
}
```

# 19.5.2.9 Print Integer Matrix

In the DetermineModelFeedbackLoops() function, there is a call to int PrintMatrix(int **M, int nrows, int ncols). This version differs to that introduced in the section concerning the conversion of strings to double values, whose prototype was int PrintMatrix(double **M, int nrows, int ncols).
Add a new global function prototype for the PrintMatrix() function to the "DiagramEngDoc.h" header file, beneath the existing double version as shown in bold, ie., int PrintMatrix(int **M, int nrows, int ncols);

```
// Global Functions
CDiagramEngDoc* GetDocumentGlobalFn(void);
double **ConvertStringToDouble(CString string, int &nrows, int &ncols);
char *StripInputString(char *input_str);
int DetermineDataDimsByStrptr(char *in_str, int &nrows, int &ncols,
int &max_row_length);
int DetermineDataDimsByStrok(char *in_str, int &nrows, int &ncols,
int &max_row_length);
double **ConvertStringMatrixToDoubleMatrix(char **str_matrix, int nrows,
int ncols);
int PrintMatrix(double **M, int nrows, int ncols);
int PrintMatrix(int **M, int nrows, int ncols);
int PrintVector(double *v, int ncols);
```