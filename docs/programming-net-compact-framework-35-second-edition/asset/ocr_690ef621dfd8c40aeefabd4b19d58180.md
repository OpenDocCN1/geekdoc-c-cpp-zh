Listing 9.2 shows RapiStartupThread.cs, a source file taken from the FindPrograms sample. It performs RAPI initialization on a background worker thread, which is more typical of what a production RAPI program would do.

# Listing 9.2: RapiStartupThread.cs with Thread-Based RAPI Startup

```
// Program Name: FindPrograms.exe
//
// File Name: RapiStartupThread.cs - Creates a background thread
// for the purpose of starting RAPI.
//
// Code from __NET Compact Framework Programming with C#_
// and __NET Compact Framework Programming with Visual Basic .NET_
// Authored by Paul Yao and David Durant.
//
using System;
using System.Threading;
using System.Windows.Forms;
using System.Runtime.InteropServices;
using System.Diagnostics;
using YaoDurant.Win32;

namespace FindPrograms
{
    // Table of reasons that WorkerThread calls into the
    // user interface thread
    public enum INVOKE_STARTUP
    {
        STARTUP_SUCCESS,
        STARTUP_FAILED,
        STATUS_MESSAGE
    }
}

/// <summary>
/// StartupThread - Wrapper class that spins a thread
/// to initialize RAPI. Calls a delegate to report status.
/// </summary>
public class StartupThread
{
    public string strBuffer; // Interthread buffer
    public INVOKE_STARTUP itReason; // Interthread reason

    private Thread m_thrd = null; // The contained thread
    private Control m_ctlInvokeTarget; // Interthread control
    private EventHandler m_deleCallback; // Interthread delegate
    private bool m_bContinue; // Continue flag
```