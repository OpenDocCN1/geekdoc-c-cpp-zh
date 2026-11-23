
## LISTING 9.4: Cleanup of Background Threads and RAPI Connection

```
private void MainForm_Closed(object sender, System.EventArgs e)
{
    // If threads are running, trigger shutdown.
    // if (this.m_thrdStartup != null)
    this.m_thrdStartup.bThreadContinue = false;
    if (this.m_thrdFindFiles != null)
        this.m_thrdFindFiles.bThreadContinue = false;

    if (m_bRapiConnected)
    {
        Rapi.CeRapiUninit();
        m_bRapiConnected = false;
    }
}
```

### 9.1.3.4 Defensive Coding

RAPI is a communications protocol, which means you must code defensively. When a connection has been established, your program must be able to handle lengthy operations—reading or writing data—that may take a long time because either the connection is slow (USB or serial), or the volume of data is large, or both. Also, when communicating between two machines, the connection may get interrupted. For example, ActiveSync is interrupted when a user removes a device from its docking cradle. In addition to interrupted connections, your code must handle the possibility that no connection—meaning no device—is available.

Lengthy operations can be caused by blocking functions, by a slow connection, or simply by the need to move a lot of data. Blocking functions return only when the requested action is finished. For example, the CeRapiInit function returns only after a RAPI connection is established, and the function hangs when no device is present. Most RAPI functions, in fact, are blocking (also called synchronous) and finish their work before returning. Functions that return a large amount of data might take several seconds or even several minutes to finish.

While these issues require some effort to address, none are entirely daunting. To avoid hanging a program’s user interface, use background threads. Without threads, an application can become unresponsive to a user’s input and perhaps make a user worry that the program has hung. Threads—and feedback to the user with progress information—help ease such user concerns.

The final challenge, a disconnected connection, can be a little more difficult to address. For individual function calls, you must use vigilance in checking return values. In addition, you will want to use exception handling (the try and catch keywords) so that when something fails deep within your code, you can escape the problem by raising an exception and recovering from the failure higher up the call stack. Exception handling simplifies the handling of unexpected failures.

## 9.2 Accessing the Object Store

The majority of RAPI functions involve reading from or writing to the object store. As detailed in Chapter 5, Storage, the object store is the RAM-based storage area with three parts: a file system, the registry, and property databases.

The Windows CE file system is very similar to the desktop file system. Both are hierarchical, supporting nested subdirectories (sometimes called folders) and long file paths that can be up to 260 characters long. The file system in the object store provides the primary storage area for a Windows CE device. Additional file systems known as installable file systems can be added to extend available storage space. Two common installable file systems are Compact Flash memory cards and Secure Digital (SD) storage cards. Both are sometimes referred to as memory cards because they contain nonvolatile flash memory, but both are used for file storage and not as program memory. You can access both object store files as well as installable file system files by using the RAPI functions.

The registry provides a hierarchy for storing application and system settings. The registry is as important for Windows CE as it is to desktop Windows. The registry contains settings that the operating system uses for a wide range of tasks; examples include device drivers to load and applications to launch at system boot time. Using RAPI functions, you can access any part of the registry of a connected Windows CE device.

The third part of the object store, property databases, provides a memory-efficient way to store and access sparsely populated record information. These databases are used by the built-in PDA applications—the calendar, inbox, task list, and contact list—for their respective storage needs. In general, a property database provides an easy way to store small, relatively static data. As the number of records increases beyond 1,000 records or as the number of changes increases, the performance of CE property databases drops. The SQL Server CE database meets the needs of large, dynamic databases that need to reside on a Windows CE device. Using RAPI functions, you have full access to any CE property database on a connected device. RAPI does not provide any direct help for SQL Server CE databases, however, and if you need to remotely update a SQL Server CE database, you would have to implement your own custom solution.

This book has RAPI sample programs for each of the three parts of the object store. Two programs, FindPrograms and FindProgramsFaster, access the file system. These programs search the device file system for executable programs. You will see how a special RAPI function, CeFindAllFiles, helps provide fast directory searches. Our registry sample program, RegShowStartup, provides details about the Windows CE system boot process. This program lists the registry entries for programs and DLLs loaded at system boot time. The property database sample program, ShowDatabases, provides a list of database volumes and databases that reside on a remotely connected device.

### 9.2.1 Using RAPI to Access Device Files

When you look at the RAPI file system functions presented earlier in Table 9.1, you see that you can create, delete, and query directories. You can also create and delete files and open, read, and write individual files. With the aid of the RAPI file system functions, your desktop-based programs can access a device file system as though it were a local file system because the RAPI file functions have parameters identical to functions used to access a local file system.

And there are other similarities as well. As mentioned earlier, Windows CE file systems and desktop Windows file systems are hierarchical and support long file paths. Files and directories have attributes, so a given file or directory—on either the desktop or a device—could be marked hidden, normal, system, or read-only. Such similarities mean you can move entire directory trees from the desktop to a device and back again.

But the two types of file systems are not exactly the same. The desktop shows its MS-DOS (and CP/M) legacy with the use of letters—C:, D:, and so on—for disk partitions that Windows CE file systems do not support. Instead, a single root directory holds all mounted file systems. For example, when you plug a Compact Flash memory card into the appropriate slot on a device, a directory with a name such as Storage Card appears in the root directory.

### Detecting the Names of Installed File Systems

While you might be tempted to hard-code a name for removable media such as Storage Card, there are variations for different Compact Flash and Smart Media storage cards. On the Pocket PC 2002, the Win32 functions FindFirstFlashCard and FindNextFlashCard enumerate the root directory name for installed file systems. These functions, unfortunately, have no RAPI equivalent.

RAPI functions make it easy, but not fast, to access a device file system. At issue here are limitations in the physical connections that do not involve what ActiveSync is doing or not doing. For example, file I/O through a USB port or a serial port connection is slow when compared with accessing files in a local file system. When designing a solution that moves data with RAPI, you need to think about minimizing the amount of data you move. When something runs too slowly, you need to measure the time taken by various parts of the operation, a process sometimes referred to as profiling (i.e., formally measuring the time taken), to help you devise strategies to identify and fix whatever is slowing down your code.

There are two basic ways to profile. The simplest involves the TickCount property in the Environment class, which returns the milliseconds since system startup. You can measure time in seconds with code such as the following:

```
int cTicks = Environment.TickCount;
// Do something.
int cSeconds = (Environment.TickCount - cTicks + 500) / 1000;
```

You can measure milliseconds by eliminating the division operation in the equation, or you can call a more precise profiling function: QueryPerformanceCounter. This Win32 function requires a P/Invoke declaration, and returns the current value for a continually running counter. A second function, QueryPerformanceFrequency, returns the rate of the counter, in units of counts per second.
