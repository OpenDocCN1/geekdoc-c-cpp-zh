Während die uralte Version unter Windows 95/98 ohne große Vorbereitungen die Funktion ausführen kann, müssen Sie unter XP/Vista/Windows 7/Windows 8 erst die nötigen Sicherheitsattribute (SeShutdownPrivilege) setzen, was unseren Code erwartungsgemäß etwas aufblähen wird.

# QuellText (statische Hilfs-Klasse)

```
using System.Runtime.InteropServices;
using System.Diagnostics;
...
static class Tools
{
    [StructLayout(LayoutKind.Sequential, Pack = 1)]
    internal struct TokenPrivileges
    {
        public int Count;
        public long Luid;
        public int Attr;
    }

    [DllImport("advapi32.dll", ExactSpelling = true, SetLastError = true)]
    static extern bool OpenProcessToken(IntPtr h, int acc, ref IntPtr phtok);

    [DllImport("advapi32.dll", ExactSpelling = true, SetLastError = true)]
    static extern bool AdjustTokenPrivileges(IntPtr htok, bool disall,
        ref TokenPrivileges newst, int len, IntPtr prev, IntPtr relen);

    [DllImport("advapi32.dll", SetLastError = true)]
    static extern bool LookupPrivilegeValue(string host, string name, ref long pluid);

    [DllImport("user32.dll", ExactSpelling = true, SetLastError = true)]
    static extern bool ExitWindowsEx(int flg, int dwReserved);

    const string SE_SHUTDOWN_NAME = "SeShutdownPrivilege";
    const int SE_PRIVILEGE_ENABLED = 0x00000002;
    const int TOKEN_ADJUST_PRIVILEGES = 0x00000020;
    const int TOKEN_QUERY = 0x00000008;

    public const int EWX_LOGOFF = 0x00000000;
    public const int EWX_SHUTDOWN = 0x00000001;
    public const int EWX_REBOOT = 0x00000002;
    public const int EWX_FORCE = 0x00000004;
    public const int EWX_POWEROFF = 0x00000008;

    public static void ExitWindows(int value)
    {
    IntPtr hproc = Process.GetCurrentProcess().Handle;
    IntPtr htp = IntPtr.Zero;
    OpenProcessToken(hproc, TOKEN_ADJUST_PRIVILEGES | TOKEN_QUERY, ref htp);
```