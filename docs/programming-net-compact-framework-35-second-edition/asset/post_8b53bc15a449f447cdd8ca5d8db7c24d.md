
public bool bThreadContinue // Continue property
{
    get { return m_bContinue; }
    set { m_bContinue = value; }
}
```

```
// <summary>
// StartupThread - Constructor
// </summary>
// <param name="ctl">Owner control</param>
// <param name="dele">Delegate to invoke</param>
public StartupThread(Control ctl, EventHandler dele)
{
    bThreadContinue = true;
    m_ctlInvokeTarget = ctl; // Who to call.
    m_deleCallback = dele; // How to call.
}
```

```
// <summary>
// Run - Init function for startup thread
// </summary>
// <returns></returns>
public bool Run()
{
    ThreadStart ts = null;
    ts = new ThreadStart(ThreadMainStartup);
    if (ts == null)
        return false;

    m_thrd = new Thread(ts);
    m_thrd.Start();
    return true;
}
```

```
// <summary>
// ThreadMainStartup - Start RAPI connection.
// </summary>
private void ThreadMainStartup()
{
    // Allocate structure for call to CeRapiInitEx.
    Rapi.RAPIINIT ri = new Rapi.RAPIINIT();
    ri.cbSize = Marshal.SizeOf(ri);

    // Call init function.
    int hr = Rapi.CeRapiInitEx(ref ri);

    // Wrap event handle in corresponding .NET object.
    ManualResetEvent mrev = new ManualResetEvent(false);
    mrev.Handle = ri.hRapiInit;
}
```

```
// Wait five seconds, then fail.
if (m_evt.WaitOne(5000, false) &&
 ri.hrRapInit == S_OK)
{
 // Notify caller that connection is established.
 itReason = INVOKE_STARTUP.STARTUP_SUCCESS;
 m_ctlInvokeTarget.Invoke(m_deleCallback);
}
else
{
 // On failure, disconnect from RAPI.
 Rapi.CeRapiUninit();

 strBuffer = "Timeout - no device present.";
itReason = INVOKE_STARTUP.STATUS_MESSAGE;
m_ctlInvokeTarget.Invoke(m_deleCallback);

 // Notify caller that connection failed.
itReason = INVOKE_STARTUP.STARTUP_FAILED;
m_ctlInvokeTarget.Invoke(m_deleCallback);
}

 // Trigger that thread has ended.
m_thrd = null;
}
} // class StartupThread
} // namespace FindPrograms
```

The StartupThread class provides a wrapper around the startup thread. We put this class into its own file to make it easy for you to reuse. This class uses the Invoke function to communicate from the background thread to the user interface thread. This class depends on having a control (or a form) and on that control having a delegate to receive the interthread calls. Our startup wrapper has three methods: a constructor, Run, and ThreadMainStartup.

The ThreadMainStartup method is the thread entry point, and it does the actual work of calling the CeRapiInitEx function to initiate the RAPI connection and calling the CeRapiUninit function if the attempt to connect fails.

A background thread allows the user interface thread to be available to receive user input. A downside to multithreaded programming is that the two threads need to be carefully crafted to avoid conflicts, which is usually very hard to reproduce because they are often related to timing and thus are hard to find. Our approach to this problem is for each thread to run in a separate class and not interact with others, with two exceptions: thread startup code and thread-safe communication code. In this code, there is a one-way communication from the worker thread to the main thread. The communication is handled by the only function in the Control class guaranteed to be thread-safe: Control.Invoke.

## Why Control.Invoke Is Thread-Safe

The Control.Invoke method is thread-safe (in both the desktop .NET Framework and the .NET Compact Framework) because it relies on an underlying Win32 feature that is guaranteed to be thread-safe. That feature is the SendMessage function, a Win32 function that has been around since the first version of Windows. This function sends a Win32 message to a window, waiting for the message to be delivered before returning. If the recipient is busy with another message, the SendMessage function blocks until the previous message has been handled. Over the years, this function has been the backbone for interthread and interprocess communication in a variety of Windows technologies, including Dynamic Data Exchange (DDE), Object Linking and Embedding (OLE), and Component Object Model (COM). It is not surprising, then, that this time-tested mechanism is also used by the .NET Control class.

The desktop .NET Framework provides two overloads for the Invoke method:

```
public virtual object Invoke(Delegate);
public virtual object Invoke(Delegate, object[]);
```

Each overload accepts a parameter of type Delegate (similar to a C function pointer). The second overload, which accepts an array of values to be used as parameters to the called function, is the version most often used in the desktop .NET Framework. The .NET Compact Framework, however, supports only the first type of overload, and because this is a .NET Compact Framework book we are going to resist the temptation to do things the desktop .NET Framework way. Here is a call to the Invoke method to notify the main thread that a successful RAPI connection has been established:

```
// Notify caller that connection is established.
itReason = INVOKE_STARTUP.STARTUP_SUCCESS;
ctlInvokeTarget.Invoke(delegateCallback);
```

The recipient of this function call is a function named StartupCallback, a member of the MainForm class in our FindPrograms sample. We cannot just pass a function pointer like we do in unmanaged C, however. Instead, we pass the .NET equivalent, a delegate of type EventHandler. Here is the declaration for the delegate, along with the other declarations needed to support the startup thread:

```
// Startup thread definitions
StartupThread thrdStartup = null;
private EventHandler deleStartup;
private bool bRapiConnected = false;
```

We initialize the delegate as follows:

```
deleStartup = new EventHandler(this.StartupCallback);
```

and then pass it to the constructor for our startup thread wrapper object:

```
// Create thread to connect to RAPI.
thrdStartup = new StartupThread(this, deleStartup);
if (!(thrdStartup.Run()))
    thrdStartup = null;
```

After creating the StartupThread object, we call the Run member to start it. This two-step approach—create the object, then initialize the object—may be familiar to C++ programmers from other object-oriented APIs. A two-step approach works because a constructor cannot easily provide a return value, nor can it report a reason when it fails. A stand-alone initialization function—Run in this example—can do both.

Our interthread delegate function, StartupCallback, takes two parameters: sender and e. The parameters have names that suggest they might be useful, but what each name suggests does not quite match with what each parameter actually contains. The first, sender, identifies the recipient of the function call—the control that is receiving the Invoke call—and not the sender as the name implies. The second parameter, e, is of type EventArgs. Because the first parameter gives us no useful information, you might suppose that the second parameter—which seems to want to contain event arguments—would yield a useful hint or two. And while EventArgs is the base class for every other event argument class, this type contains no event data. So, where does that leave us? With two parameters that are essentially empty.

Because neither parameter is useful, we structure our code so that this function has only one possible caller, the thread wrapper object, StartupThread. The recipient of the call then accesses that caller's public data to receive any parameters needed for the interthread function call and responds accordingly. Because of the way the Invoke method works, our background thread is blocked while the main thread runs the Invoke target function. In this way, our code is thread-safe.

Listing 9.3 shows the code for the StartupCallback function, which receives an interthread call courtesy of the Invoke method in the Control class.

```
LISTING 9.3: StartupCallback Accepting Invoke Calls from the Startup Thread
private void
StartupCallback(object sender, System.EventArgs e)
{
INVOKE_STARTUP it = this.m_thrdStartup.itReason;
switch(it)
{
case INVOKE_STARTUP.STARTUP_SUCCESS:
m_bRapiConnected = true;
EnableUI();
break;
case INVOKE_STARTUP.STARTUP_FAILED:
ResetUI();
break;
case INVOKE_STARTUP.STATUS_MESSAGE:
sbarMain.Text = m_thrdStartup.strBuffer;
break;
}
}
```

A key element connecting the main thread to the startup thread is the connection status flag, m_bRapiConnected. When the startup thread establishes the RAPI connection, it sends the main thread a STARTUP_SUCCESS code, and the main thread sets the connected flag to true:

```
m_bRapiConnected = true;
```

This flag reminds us to shut down our RAPI connection at the appropriate time. For example, as shown in Listing 9.4, when the main form closes, we also shut down any running worker threads.
