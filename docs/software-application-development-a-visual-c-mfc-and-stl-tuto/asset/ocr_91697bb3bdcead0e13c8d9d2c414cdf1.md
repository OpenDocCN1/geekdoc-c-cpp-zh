```
{
    length_Y = nrows;
}
else
{
    length_Y = ncols;
}

// If incoming signal length not equal to length of init. cond.
member variable vec, m_dICVector
if(length_Y != m_iLength)
{
    sMsgTemp.Format("\\nCIntegratorBlock::OperateOnData(\\n");
    sMsg+=sMsgTemp;
    sMsgTemp.Format("* Input signal is not of same dimension as initial
condition vector.");
    sMsg+=sMsgTemp;
    sMsgTemp.Format("* Aborting integration operation.");
    sMsg+=sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDhelp); // msg. box
    valid = -1; // dimensionality error
    return valid;
}
else
{
    m_iNrowsOut = nrows; // assign the no. of rows of the output
matrix signal for memory deletion purposes
}

// SET TIME COUNT REF AND NO. OF TIMES THE FN IS CALLED AT THIS TIME
POINT
if(m_i_t_cnt_ref == t_cnt)
{
    m_iNCallsPerTimeCnt++;
}
else
{
    m_i_t_cnt_ref = t_cnt;
    m_iNCallsPerTimeCnt = 1;
}

// WRITE DATA TO OUTPUT SIGNAL IF ALREADY DETERMINED ON A PREVIOUS
CALL
if(m_iNCallsPerTimeCnt > 1)
{
    valid = WriteDataToOutputSignal(m_dMatrixOut, nrows, ncols);
    return valid;
}

// -- MEMORY NEW
Y.at_t = new double[length_Y];
if(t_cnt == 0) // allocate memory for y_vec only a t_0
{
    m_y_at_t_minus_h = new double[length_Y];
    m_y_dot_at_t_minus_h = new double[length_Y]; // allocate an array
of doubles
```