```
// Check validity of input
if(m_dGainMatrix == NULL)
{
    sMsgTemp.Format("\n\n WARNING!: Incorrect gain scalar/vector/
    matrix input. \n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Please enter consistent
    numerical data. \n");
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDhelp);
    sMsg.Format(""); // reset the msg since within a while loop
}
else
{
    input = 1;
}
}
}
```

Augment the CGainBlock destructor to delete the memory allocated for the two-dimensional double array, "m_dGainMatrix" (upon block deletion), as shown in the following.

```
CGainBlock::~CGainBlock(void)
{
    int i;
    // MEMORY DEALLOCATION
    // Delete the input data matrix whose memory was allocated in
    // ConvertStringMatrixToDoubleMatrix()
    if(m_dGainMatrix != NULL)
    {
        for(i=0; i<m_nRows; i++)
        {
            delete [] m_dGainMatrix[i];
        }
        delete [] m_dGainMatrix;
        m_dGainMatrix = NULL;
    }
    // Reset member vars.
    m_nRows = 0;
    m_nCols = 0;
}
```

Augment the CGainBlock constructor to set the member variable, "m_dGainMatrix", given the CString value, "m_strGainValue", defined earlier. This is done so that the block has a default starting value.

```
CGainBlock::CGainBlock(CSysModel *pParentSystemModel, CPoint blk_posn,
EBlockShape e_blk_shape) :
CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
    ...
    // Initialize m_dGainMatrix to have the default numerical value of
    // the CString arg. (a non-NULL value).
```