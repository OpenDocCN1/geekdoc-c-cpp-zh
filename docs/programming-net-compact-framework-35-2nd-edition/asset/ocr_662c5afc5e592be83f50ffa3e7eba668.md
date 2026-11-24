```
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowDoubleByVal(Double val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowDoubleByRef(ref Double val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowCharByVal(Char val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowCharByRef(ref Char val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowStringByVal(String val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowStringByRef(ref String val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowStringByVal(StringBuilder val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern
void ShowStringByRef(ref StringBuilder val);
```

```
public static void
CallWin32Lib(String strVal, String strType, Boolean bByRef)
{
    // User selection -- Boolean
    if (strType == "Boolean")
    {
        Boolean b = true;
        if (strVal == "true") b = true;
        else if (strVal == "false") b = false;
        else
        {
            MessageBox.Show("Boolean needs true or false",
                frmMain.strApp);
            return;
        }
        if (bByRef)
        {
            ShowBooleanByRef(ref b);
        }
        else
        {
            ShowBooleanByVal(b);
        }
    }
    // User selection -- Byte
    //
    // else if (strType == "Byte")
    {
        Byte bytVal = Byte.Parse(strVal);
```