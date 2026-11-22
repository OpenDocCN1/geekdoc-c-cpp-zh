
## 第14章. 计算机环境与计算机信息

本章提供了一系列练习，帮助你练习并提升使用内置 C# 方法获取计算机信息的知识。本章包含的练习主题包括确定桌面目录位置、处理器数量、驱动器信息、操作系统版本、计算机名称、系统运行时间及其他相关主题。

本章使用的关键类包括 Environment 和 DriveInfo。

| 1. | 编写一个程序，获取并打印桌面目录的位置。提示：Environment.GetFolderPath(Environment.SpecialFolder.Desktop) using System; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { string myDesktop = Environment.GetFolderPath(Environment.SpecialFolder.Desktop); Console.WriteLine(myDesktop); Console.ReadKey(); } } } |
|---|---|
| 2. | 编写一个程序，确定并打印以下内容：1. 此计算机中的驱动器总数 2. 此计算机中所有驱动器的列表 提示：DriveInfo.GetDrives using System; using System.IO; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { DriveInfo[] drivelist = DriveInfo.GetDrives(); int numberOfDrives = drivelist.Length; int index = numberOfDrives; Console.WriteLine("The number of drives in this computer = {0}", numberOfDrives); while (index > 0) { index--; // We are using this variable as the array index to go through the list. Console.WriteLine("Drive name: {0}", drivelist[index].Name); Console.ReadKey(); } } } |
| 3. | 编写一个程序，打印此计算机上驱动器的以下信息：1. 驱动器名称 |

- 2. 卷标
- 3. 总驱动器大小
- 4. 可用空闲空间
- 5. 驱动器格式
- 6. 驱动器类型
- 7. 驱动器的根目录

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DriveInfo[] drivelist = DriveInfo.GetDrives();
            int numberOfDrives = drivelist.Length;
            int index = numberOfDrives;
            Console.WriteLine("The number of drives in this computer is={0}\n", numberOfDrives);
            if (index > 0)
            {
                while (index > 0)
                {
                    index--;
                    Console.WriteLine("Drive name : {0}", drivelist[index].Name);
                    if (drivelist[index].IsReady)
                    {
                        Console.WriteLine("\tVolume Label : {0}", drivelist[index].VolumeLabel);
                        Console.WriteLine("\tTotal Drive Size (bytes) : {0}", drivelist[index].TotalSize);
                        Console.WriteLine("\tTotal Free Space (bytes) : {0}", drivelist[index].TotalFreeSpace);
                        Console.WriteLine("\tAvail. Free Space to current user: {0}", drivelist[index].AvailableFreeSpace);
                        Console.WriteLine("\tDrive Format : {0}", drivelist[index].DriveFormat);
                        Console.WriteLine("\tDrive Type : {0}", drivelist[index].DriveType);
                        Console.WriteLine("\tRoot Directory : {0}", drivelist[index].RootDirectory);
                    }
                    else
                        Console.WriteLine("The drive is not ready for reading of its data");
                }
            }
            else
                Console.WriteLine("There are no drives in this computer");
            Console.ReadKey();
        }
    }
}
```

| 4. 将 USB 闪存盘（拇指驱动器）插入计算机，并再次运行上一题的解决方案。USB 闪存盘显示的驱动器类型是什么？ | Removable |
|---|---|

### Environment 类

| 5. 打印当前运行的 .NET CLR 的主版本号、次版本号、生成号和修订号的字符串。 using System; | |
|---|---|

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string version = Environment.Version.ToString();
            Console.WriteLine("The .NET version is {0}", version);
            Console.ReadKey();
        }
    }
}
```

6. 编写一个程序，打印当前运行程序的命令行。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string commandLine = Environment.CommandLine;
            Console.WriteLine("The command line is\n: {0}", commandLine);
            Console.ReadKey();
        }
    }
}
```

7. 编写一个程序，打印当前运行程序的命令行参数。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] commandlineArgs = Environment.GetCommandLineArgs();
            if (commandlineArgs.Length > 0)
            {
                foreach (string s in commandlineArgs)
                {
                    Console.Write("{0} ", s);
                }
                Console.WriteLine("\n");
            }
            else
            {
                Console.WriteLine("There are no command line arguments for this process");
            }
            Console.ReadKey();
        }
    }
}
```

8. 编写一个程序，确定并打印此计算机上运行的操作系统版本。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("The OS version is {0}", Environment.OSVersion);
        }
    }
}
```

| 9. 确定并打印是否在 64 位 Windows 上运行。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            if (Environment.Is64BitOperatingSystem)<br>                Console.WriteLine("The OS version is 64-bit");<br>            else<br>                Console.WriteLine("The OS version is not 64-bit");<br>            Console.ReadKey();<br>        }<br>    }<br>} |
|---|---|
| 10. 确定并打印你正在使用的计算机名称。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string computerName = Environment.MachineName;<br>            Console.WriteLine("The computer name is: {0}", computerName);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 11. 获取并以秒为单位打印系统运行时间。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            long uptime = Environment.TickCount; // This is in milliseconds<br>            Console.WriteLine("Uptime (in seconds): {0}", uptime / 1000);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 12. 编写一个程序，打印你登录计算机时使用的用户名。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string userName = Environment.UserName;<br>            Console.WriteLine("The user name is: {0}", userName); |

13. 编写一个程序，确定并打印此计算机有多少个处理器。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int iProcessorCount = Environment.ProcessorCount;
            Console.WriteLine("# Processors ={0}", iProcessorCount);
            Console.ReadKey();
        }
    }
}
```

14. 识别并打印此计算机上所有逻辑驱动器的列表。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] logicalDrivelist = Environment.GetLogicalDrives();
            Console.WriteLine("The number of logical drives on this computer={0}", logicalDrivelist.Length);
            if (logicalDrivelist.Length > 0)
            {
                Console.WriteLine("And their names are:");
                for (int j = 0; j < logicalDrivelist.Length; j++)
                Console.WriteLine("logical drive[{0}] = {1}", j, logicalDrivelist[j]);
            }
            Console.ReadKey();
        }
    }
}
```

- E1 编写一个程序，以天、小时、分钟和秒确定系统运行时间。

