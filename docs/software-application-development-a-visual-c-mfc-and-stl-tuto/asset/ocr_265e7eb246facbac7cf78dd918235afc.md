```
delete [] stripped_str; // stripped_str memory allocated in
StripInputString();
delete [] stripped_str_copy; // copy of stripped string
for(i=0; i<nrows; i++)
{
delete [] str_matrix[i];
}
delete [] str_matrix;
return d_matrix;
}
```

The ConvertStringToDouble() function initially typecasts the CString variable into a character array and then copies it into the input string variable, "input_str", of type pointer-to-char. Then the input string is stripped of potentially unnecessary user-entered characters at the front or back of the string. The stripped string is then copied before being passed into the DetermineDataDimsByStrptrk() or DetermineDataDimsByStrtok() functions, since both make use of a strtok() call that alters the input string argument. The number of rows and columns of data, including whether the data is valid, and the maximum row length are returned by the latter functions before memory is allocated for a string matrix, "str_matrix", to hold the rows of string input data. A strtok() call is used to extract the rows of string data separated by a semicolon (";"), and these are stored in the "str_matrix". Finally, if there is a consistent number of columns for each row of data (valid = 1), ConvertStringMatrixToDoubleMatrix() is called to convert the two-dimensional matrix of pointers-to-char to a two-dimensional matrix of pointers-to-double; otherwise, (valid = 0) "d_matrix" is set to NULL, and the number of rows and columns is set to zero.

# 10.2.2 Add a Global StripInputString() Function

Add a global function to the "DiagramEngDoc.cpp" source file with the following prototype: char *StripInputString(char *input_str). Place the declaration in the "DiagramEngDoc.h" header file under the "Global Functions" section and edit the code as shown in the following.

```
char *StripInputString(char *input_str)
{
int length = 0; // length of stripped string
int number_present = 0; // flag indicating whether a number is
present in the string
char *ptr_begin = NULL; // the base address of the new char array
beginning at a number of decimal point
char *ptr_char = NULL; // a ptr to the next number in the array
char *ptr_end = NULL; // a ptr to the position just after the
last number in the array
char *ptr_strip = input_str; // a ptr to the str being searched
incrementally one character at a time
char *stripped_str = NULL; // the new string with unnec. chars
removed.
CSmsg sMsg; // main msg string
CString sMsgTemp; // temp msg string
UINT nType = MB_OK; // style of msg. box
UINT nHelp = 0; // help context ID for the msg.
// GET THE NEW CHAR ARRAY BEGINNING AT THE FIRST MINUS SIGN, NUMBER,
// OR DECIMAL POINT
ptr_begin = strpbrk(input_str, "-.0123456789.");
```