```
[DllImport("coredll.dll")]
public static extern int GetLastError());

public struct PROCESS_INFORMATION
{
    public IntPtr hProcess;
    public IntPtr hThread;
    public int dwProcessId;
    public int dwThreadId;
};

public enum CREATE_FLAG
{
    CREATE_SUSPENDED = 4,
    CREATE_NEW_CONSOLE = 0x10,
}

private void
cmdStart_Click(object sender, System.EventArgs e)
{
    string strPath = textPath.Text;
    PROCESS_INFORMATION pi = new PROCESS_INFORMATION();
    int bOk = CreateProcess(strPath, 0, 0, 0, 0, 0, 0, 0, 0,
    ref pi);
    if (bOk > 0)
    {
        CloseHandle(pi.hProcess);
        CloseHandle(pi.hThread);
    }
    else
    {
        MessageBox.Show("CreateProcess Failed", strAppName);
    }
}
```

# 3.3.5.1 Example: MemoryStatus

To pass a managed-code structure to native code, you declare the structure parameter as a by-reference parameter. An example of a function that takes a pointer to a structure as a parameter is the GlobalMemoryStatus function, a Win32 function that returns information about system memory. The declaration for this Win32 function takes the following form:

```
void GlobalMemoryStatus(LPMEMORYSTATUS lpBuffer);
```

Here is the equivalent P/Invoke declaration:

```
[DllImport("coredll.dll")]
public static extern
void GlobalMemoryStatus(ref MEMORYSTATUS lpBuffer);
```