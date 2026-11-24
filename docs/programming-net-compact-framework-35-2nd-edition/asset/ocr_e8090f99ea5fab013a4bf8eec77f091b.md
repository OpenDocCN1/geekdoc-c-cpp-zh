other pieces of information: the registry key type (iType) and the number of bytes in the value (cbData).

Set a registry value by calling the CeRegSetValueEx function. Here are three overloaded versions of this function in our library:

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeRegSetValueEx (IntPtr hKey, string lpValueName,
int Reserved, REGTYPE dwType, IntPtr lpData, int cbData);
```

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeRegSetValueEx (IntPtr hKey, string lpValueName,
int Reserved, REGTYPE dwType, string lpData, int cbData);
```

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeRegSetValueEx (IntPtr hKey, string lpValueName,
int Reserved, REGTYPE dwType, ref int lpData, int cbData);
```

The parameters to the CeRegSetValueEx function are similar to those passed to the CeRegQueryValueEx function. One difference is that there are fewer reference values (the ref keyword) because this function does not have to tell us the data type or the size of the input data. Here is how to call this function to write a string value named Launch90:

```
string strPath = @"\Windows\word.exe";
int cbData = (strPath.Length + 1) * 2;
Rapi.CeRegSetValueEx(hKeyInt, "Launch90", 0,
Rapi.REGTYPE.REG_SZ, strPath, cbData);
```

Before shutting down, be sure that your program closes any registry key you opened, using the CeRegCloseKey function as defined here:

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern int CeRegCloseKey (IntPtr hKey);
```

Listing 9.10, which we present at the end of this discussion, shows the registry enumeration code from RegShowStartup. This RAPI sample program shows two different enumeration functions: CeRegEnumKeyEx enumerates registry keys, and CeRegEnumValue enumerates the values in a given key. This sample program lists the startup programs in Windows CE and the startup DLLs. Figure 9.3 shows the startup programs for a Pocket PC as listed by RegShowStartup.