```
ref cbData());
char [ ] ach = { '\0' };
strBuffer = strName.Trim(ach) + " = " +
    str.Trim(ach);
}
else if (iType == Rapi.REGTYPE.REG_BINARY)
{
    // Fetch binary array of short values.
    char [ ] ach = { '\0' };
    strBuffer = strName.Trim(ach) + " = ";

    // Allocate buffer of short values.
    Int16 sh = 0;
    IntPtr iptr;
    int cBytesOfShort = Marshal.SizeOf(sh);
    int cbData = cBytesOfShort * 5;
    iptr = Marshal.AllocCoTaskMem(cbData);

    // Fetch array of short values.
    Rapi.CERegQueryValueEx(hKeySearchNode,
        strName, 0, ref iType, iptr,
        ref cbData);

    // Copy array to managed array.
    Int16 cElements = cbData / cBytesOfShort;
    Int16 [ ] ash = new Int16 [ cElements ];
    Marshal.Copy(iptr, ash, 0, cElements);
    Marshal.FreeCoTaskMem(iptr);

    // Add values to string for display.
    for (int i = 0; i < cElements; i++)
    {
        strBuffer = strBuffer + ash[i] + " ";
    }
}
else
{
    strBuffer = strName + " not expected type";
}
itReason = INVOKE_ENUMREG.ENUMREG_NEWVALUE;
this.m_ctlInvokeTarget.Invoke(m_deleCallback);
} // for
} // if

Rapi.CERegCloseKey(hKeySearchNode);

// Trigger end of enumeration.
itReason = INVOKE_ENUMREG.ENUMREG_ENDED;
this.m_ctlInvokeTarget.Invoke(m_deleCallback);
```