```
// Trigger that shutdown is complete.
thrd = null;
return;
}

// Keys or values?
if (this.m_bKeys) // Enumerate keys.
{
    int iIndex = 0;
    while (iResult == Rapi.ERROR_SUCCESS && m_bContinue)
    {
        string strKeyName = new string('\0', 32);
        int cblength = 32;
        iResult = Rapi.CeRegEnumKeyEx(
        hkeySearchNode, iIndex++,
        strKeyName, ref cblength,
        0, 0, 0, 0);
        if (iResult == Rapi.ERROR_SUCCESS && m_bContinue)
        {
            itReason = INVOKE_ENUMREG_ENUMREG_NEWKEY;
            strBuffer = strKeyName;
            this.m_ctlInvokeTarget.Invoke(m_deleCallback);
        }
    } // while
}
else // Enumerate values.
{
    int iIndex;
    for (iIndex = 0; iResult == Rapi.ERROR_SUCCESS &&
    m_bContinue; iIndex++)
    {
        int cbName = 32;
        string strName = new string('\0', 16);
        Rapi.REGTYPE iType = 0;
        int cblength = 0;
        // Enumerate key names only (not values).
        iResult = Rapi.CeRegEnumValue(hkeySearchMode,
        iIndex, strName, ref cbName,
        IntPtr.Zero, ref iType, IntPtr.Zero,
        ref cbLength);
        if (iResult == Rapi.ERROR_SUCCESS && m_bContinue)
        {
            if (itype == Rapi.REGTYPE.REG_SZ) // string
            {
                int cbData=32;
                string str = new string(new char[cbData]);
                Rapi.CeRegGetValueEx(hkeySearchMode,
                strName, 0, ref iType, str,
```