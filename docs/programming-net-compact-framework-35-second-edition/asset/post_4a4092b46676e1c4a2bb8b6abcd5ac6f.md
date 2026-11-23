
later. Another disadvantage is that your auto-start program usually has to let another program know of the start or stop event, which leaves you having to pick an interprocess communication technique. The callback approach, which we discuss next, involves more code but ends up providing a more elegant solution than the auto-start approach.

## 9.3.2 The Callback Approach

ActiveSync supports a second notification mechanism, an Advise Sink. This COM-oriented approach involves creating an IDccMan COM object provided by the RAPI libraries. To get a callback, you must create an object that exposes the IDccManSink interface, which gets called when a connection has started or stopped.

ActiveSync uses TCP/IP for its connections. IP networking is so versatile that the IP connection can run on a wide range of physical media, including USB, serial, infrared, and Bluetooth—and, of course, over both wired and wireless networks. For most of the other RAPI operations, the use of TCP/IP is transparent to your application. When you use the callback method for notifications, however, ActiveSync sends you the IP address for the connected device. You can use this IP address to establish a socket connection to a device if you want to establish a direct link to a running program on your device.

Listing 9.12 shows the RapiConnectDetect.cs source file, which has the C# declarations needed for the two interfaces used to detect changes to an ActiveSync connection. This source file is part of FindProgramsOnConnect, the latest installment in our ongoing saga of running programs on a device from a desktop using RAPI. In this episode, our hero automatically starts a search when a device connection is detected. It uses the faster of the two search methods and so provides a complete list of executable programs whenever a device is connected.

### Listing 9.12: RapiConnectDetect.cs for Detecting ActiveSync Connections

```csharp
// Program Name: FindProgramsOnConnect.exe
//
// File Name: RapiConnectDetect.cs - Creates an ActiveSync COM
// object of type IDccMan and an Advise Sink of type IDccManSink
// to detect the start and end of ActiveSync connections
//
// Code from _.NET Compact Framework Programming with C#_
// and _.NET Compact Framework Programming with Visual Basic .NET_
// Authored by Paul Yao and David Durant.

using System;
using System.Windows.Forms;
using System.Runtime.InteropServices;

namespace FindPrograms
{
    // Reason we are calling
    public enum INVOKE_CONNECT
    {
        START,
        STOP,
    }

    /// <summary>
    /// Provides notifications of ActiveSync connection
    /// </summary>
    public class RapiConnectDetect : IDccManSink
    {
        public INVOKE_CONNECT itReason; // Interthread reason

        private EventHandler m_deleCallback; // Callback delegate
        private Control m_ctlTarget; // Target for Invoke calls

        private IDccMan m_pDccMan = null; // RAPI-provided object
        private bool m_Connected = false; // Connection state
        private int m_AdviseSinkCookie = 0; // Advise Sink context

        [DllImport("ole32.dll"), PreserveSig]
        private static extern int
        CoCreateInstance(
            [In] ref Guid clsid,
            [MarshalAs(UnmanagedType.Interface)]
            object punkOuter,
            [MarshalAs(UnmanagedType.I4)] int context,
            [In] ref Guid iid,
            [In, Out, MarshalAs(UnmanagedType.LPArray)]
            IDccMan[] ppDcMan);

        public const int CLSCTX_INPROC_SERVER = 1;

        /// <summary>
        /// RapIconnectDetect -- class constructor
        /// </summary>
        /// <param name="dele"></param>
        public RapiConnectDetect(Control ctl, EventHandler dele)
        {
            m_deleCallback = dele; // Callback for notifications
            m_ctlTarget = ctl; // Control to notify
        }

        public bool Init()
        {
            System.Guid IID_IDccMan = new
            System.Guid("7A8BB841-812A-11CF-8011-00AA005AFB78");
            System.Guid CLSID_DccMan = new
            System.Guid("499C0C20-A766-11CF-8011-00AA005AFB78");

            IDccMan[] pTempArray = new IDccMan[1];
            int iErr = CoCreateInstance(ref CLSID_DccMan, null,
            CLSCTX_INPROC_SERVER, ref IID_IDccMan, pTempArray);

            if (pTempArray[0] == null)
                return false;

            m_pDccMan = pTempArray[0];

            return true;
        }

        /// <summary>
        /// <Enable -> Toggle Advise Sink operation>
        /// </summary>
        /// <param name="bEnable">
        public void Enable(bool bEnable)
        {
            if (bEnable && m_AdviseSinkCookie == 0)
            {
                IDccManSink idcc = (IDccManSink)this;
                m_pDccMan.Advise(idcc, ref m_AdviseSinkCookie);
            }

            if (!bEnable && m_AdviseSinkCookie != 0)
            {
                m_pDccMan.Unadvise(m_AdviseSinkCookie);
                m_AdviseSinkCookie = 0;
            }
        }

        // IDccManSink interface functions
        //
        public int OnLogAnswered() { return 0; } // Line detected
        public int OnLogActive() { return 0; } // Line active

        /// <summary>
        /// OnLogIdAddr - First event when it makes sense to
        /// try to do any real work with target device
        /// </summary>
        /// <param name="dwIPAddr"></param>
        /// <returns></returns>
        public int OnLogIPAddr(int dwIPAddr) // Link established.
        {
            if (m_Connected) // Notify only if not connected.
            {
                this.itReason = INVOKE_CONNECT.START;
                this.m_ctlTarget.Invoke(this.m_deleCallback);
                m_Connected = true;
            }
            return 0;
        }

        /// <summary>
        /// OnLogDisconnection - Connection ended.
        /// </summary>
        /// <returns></returns>
        public int OnLogDisconnection()
        {
            if (m_Connected) // Notify only if connected.
            {
                this.itReason = INVOKE_CONNECT.STOP;
                this.m_ctlTarget.Invoke(this.m_deleCallback);
                m_Connected = false;
            }
            return 0;
        }

        public int OnLogListen() { return 0; }
        public int OnLogTerminated() { return 0; }
        public int OnLogInactive() { return 0; }
        public int OnLogError() { return 0; }
    } // class RapiConnectDetect

    #region IDccMan Definitions
    /// <summary>
    /// IDccMan - Interface of COM component provided by RAPI
    /// </summary>
    [Guid("a7b88841-a812-11cf-8011-00aa00389ab78"),
    InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    interface IDccMan : // ActiveSync notification interface
    {
        void Advise(IDccManSink pDccSink, ref int pdwContext);
        void Unadvise(int dwContext);
        void ShowCommSettings();
        void AutoConnectEnable();
        void AutoConnectDisable();
        void ConnectNow();
        void DisconnectNow();
        void SetIconDataTransferring();
        void SetIconNoDataTransferring();
        void SetIconError();
    }

    /// <summary>
    /// IDccManSink - Interface we implement to grab notifications
    /// </summary>
    [InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    interface IDccManSink
    {
        [PreserveSig] int OnLogIPAddr(int dwIPAddr);
        [PreserveSig] int OnLogTerminated();
        [PreserveSig] int OnLogActive();
        [PreserveSig] int OnLogInactive();
        [PreserveSig] int OnLogAnswered();
        [PreserveSig] int OnLogListen();
        [PreserveSig] int OnLogDisconnection();
        [PreserveSig] int OnLogError();
    }
    #endregion
} // namespace FindPrograms
```

One of the most interesting aspects of the connection detection callback mechanism is that we do not create a separate thread for the callback mechanism. Instead, we run on the program's user interface thread. At first glance, this might seem like the wrong approach to take. After all, any work on the user interface thread can cause unwanted delays in the responsiveness of a program's user interface.

But the work of an Advise Sink, generally speaking, can be done very quickly. What is more important, however, is that an Advise Sink is an interprocess communication that relies on the time-tested Win32 message delivery mechanism (the GetMessage or PeekMessage "message pump" function). If we did decide to put the callback on a background thread, we would need to tell the .NET Framework to run the message pump. The desktop .NET Framework provides us with some help to do just that, namely a static method named DoEvents in the System.Windows.Forms.Application class. A property of that same class, MessageLoop, would even let us know whether a message loop already existed in the thread (in which case we would not have to call the DoEvents method). Without a message loop on its thread, an Advise Sink would
