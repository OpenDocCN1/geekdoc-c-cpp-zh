CAnnotation objects, "m_lstAnnotation". The data-writing function simply iterates through the list of annotations and calls the CAnnotation::WriteAnnotationDataToFile() method upon the pointer-to-CAnnotation, as shown bold in the following.

```
void CSystemModel::WriteSystemModelDataToFile(ofstream &fout)
{
	char strVar[L_FILE_IO_STR];
	list<CAnnotation*>::iterator it_an; // annotation list iterator
	list<CBlock*>::iterator it_blk; // blk list iterator
	list<CCConnection*>::iterator it_con; // connection list iterator
	// AfxMessageBox("\n CSystemModel::WriteSystemModelDataToFile()\n",
	MB_OK, 0);
	// Write member data to file.
	strcpy(strVar, m_strModelName);
	fout << strVar << endl;
	fout << m_dATOL << endl;
	fout << m_dRTOL << endl;
	fout << m_dTimeStart << endl;
	fout << m_dTimeStepSize << endl;
	fout << m_dTimeStop << endl;
	strcpy(strVar, m_strIntegrationMethod);
	fout << strVar << endl;
	strcpy(strVar, m_strTimeStepType);
	fout << strVar << endl;
	strcpy(strVar, m_strWarning);
	fout << strVar << endl;
	// Iterate through the block list calling WriteBlockDataToFile()
	for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
	{
		(*it_blk)->WriteBlockDataToFile(fout);
	}
	// Iterate through the connection list calling
	// WriteConnectionDataToFile()
	for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end();
	it_con++)
	{
		(*it_con)->WriteConnectionDataToFile(fout);
	}
	// Iterate through the annotation list calling
	// WriteAnnotationDataToFile()
	for(it_an = m_lstAnnotation.begin(); it_an != m_lstAnnotation.end();
	it_an++)
	{
		(*it_an)->WriteAnnotationDataToFile(fout);
	}
}
```

The data-reading method, ReadSystemModelDataFromFile(), uses a while loop to iterate through the contents of the input data file, reading each line until the end of the file. A string comparison, using strcmp(), is made to filter the identifier denoting the type of object to be reconstructed