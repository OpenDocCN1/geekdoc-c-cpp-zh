# 10.3.2 AUGMENT THE CGAINBLOCK CLASS

Add two new private integer member variables to the CGainBlock class, with the names, "m_nNrows" and "m_nNcols", to be assigned the dimensions of the double matrix returned by ConvertStringToDouble().

Augment the BlockDlgWndParameterInput() function as shown in the following to delete the possibly existing data, convert the input string to a double matrix, and check for correct user input.

```
void CGainBlock::BlockDlgWndParameterInput()
{
	int i;
	int input = 0; // input: (0) incomplete, (1) complete
	CString mSmsg; // string msg. to be displayed
	CString mSmsgTemp; // temp string msg.
	UINT nType = MB_OK; // style of msg. box
	UINT nIDhelp = 0; // help context ID for the msg.

	// Create a dialog object. of class CGainBlockDialog : public CDialog
	CGainBlockDialog odlg;

	// Set the dialog class vars using the block class vars
	odlg.m_iGainType = m_iGainType;
	odlg.m_strGainValue = m_strGainValue;

	// While input not correct
	while(input == 0)
	{
		// Return val of DoModal() fn of ancestor class CDialog is
		// checked to determine which btn was clicked.
		if(odlg.DoModal() == IDOK)
		{
			// Assign CGainBlockDialog variable values to CGainBlock
			// variable values.
			m_strGainValue = odlg.m_strGainValue;
			m_iGainType = odlg.m_iGainType;

			// Print msg with variable value.
			//Smsg.Format("\nCGainBlock::BlockDlgWndParameterInput(),
			// m_strGainValue = %s\n", m_strGainValue);
			//AfxMessageBox(mSmsg, nType, nIDhelp);
		}
	}

	// DELETE POSSIBLY EXISTING MATRIX
	// Delete the input data matrix whose memory was allocated in
	// ConvertStringMatrixToDoubleMatrix()
	if(m_dGainMatrix != NULL)
	{
		for(i=0; i<m_nNrows; i++)
			delete [] m_dGainMatrix[i];
		delete [] m_dGainMatrix;
	}

	// Convert the input string to a double matrix.
	m_dGainMatrix = ConvertStringToDouble(m_strGainValue, m_iNrows,
		m_iNcols);
	//PrintMatrix(m_dGainMatrix, m_iNrows, m_iNcols);
```