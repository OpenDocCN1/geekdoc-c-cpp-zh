matrix with "nrows" number of rows will be the destructor of the class whose member variable of the form "double **matrix" was assigned the returned matrix or the function in which the returned matrix was assigned.

The character data are extracted from each row of data, using strtok(), which returns the address of a pointer-to-char of the (next) token, character, or group of characters, separated by white space (" "). This array of ASCII character(s), or string, is then converted to a double type using the "ASCII to floating number" conversion function atof().

# 10.2.5 ADD GLOBAL DIAGNOSTIC PRINTING FUNCTIONS

Add a function to print a matrix to the project with the prototype, int PrintMatrix(double **M, int nrows, int ncols), and place the declaration in the "DiagramEngDoc.h" header file. Place the function definition in the "DiagramEngDoc.cpp" source file and edit it as follows.

```
int PrintMatrix(double **M, int nrows, int ncols)
{
 int i;
 int j;
 CString sMsg; // main msg string
 CString sMsgTemp; // temp msg string
 UINT nType = MB_OK; // style of msg. box
 UINT nIDHelp = 0; // help context ID for the msg.
 // If the matrix is NULL then return.
 if (M == NULL)
 {
 return 1;
 }
 sMsgTemp.Format("\n PrintMatrix()\n" );
 sMsg += sMsgTemp;
 // Print Matrix
 sMsgTemp.Format("\n" );
 sMsg += sMsgTemp;
 for(i=0; i<nrows; i++)
 {
 for(j=0; j<ncols; j++)
 {
 //sMsgTemp.Format( " $=10.3e", M[i][j]); // left adjusted,
 // total width 10, 3 decimal places, exponential notation
 sMsgTemp.Format( " %1f", M[i][j]); // standard double
 formatting
 sMsg += sMsgTemp;
 }
 sMsgTemp.Format("\n" );
 sMsg += sMsgTemp;
 }
 sMsgTemp.Format( "\n" );
 sMsg += sMsgTemp;
 // Display msg. box
 AfxMessageBox(sMsg, nType, nIDHelp);
 return 0;
}
```