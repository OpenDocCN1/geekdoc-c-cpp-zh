```
else if(m_iMultType == 1) // Matrix op.
{
    if(sign == "**")
    {
        MatrixMultiply(nrows_A, ncols_A, ncols_B, A, B, R);
    }
    else if(sign == "/")
    {
        valid = -3; // dimensionality error
    }
}
else if(ncols_A != nrows_B) // Matrices can't be multiplied or divided or operated upon
{
    valid = -3; // dimensionality error
}
```

```
// -- ERROR MESSAGES
if(valid == -1)
{
    sMsgTemp.Format("\n WARNING: error in usage of Divide-Multiply block.\n");
    sMsg += sMsgTemp;
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check that the matrix to be inverted is not singular for division operation.\n");
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
}
```

```
else if(valid == -2)
{
    sMsgTemp.Format("\n WARNING: error in usage of Divide-Multiply block.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check that the denominator is not zero for division operation.\n");
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
}
```

```
else if(valid == -3)
{
    sMsgTemp.Format("\n WARNING: error in usage of Divide-Multiply block.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check data dimensionality of all inputs arguments.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check the type of multiplication/division selected: Elemental or Matrix.\n");
    sMsg += sMsgTemp;
    sMsgTemp.Format("\n Check the order of operations (top-down order of ports).\n");
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
}
```