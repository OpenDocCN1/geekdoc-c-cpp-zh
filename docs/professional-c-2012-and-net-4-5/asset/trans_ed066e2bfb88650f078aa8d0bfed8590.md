

当表单准备就绪后，代码由两个事件组成——一个用于表单加载时，另一个用于最终用户在列表框中进行驱动器选择时。此表单的代码如下所示：

```
using System;
using System.IO;
using System.Windows.Forms;

namespace DriveViewer
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            DriveInfo[] di = DriveInfo.GetDrives();
            foreach (DriveInfo itemDrive in di)
                listBox1.Items.Add(itemDrive.Name);
        }

        private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
        {
            DriveInfo di = new DriveInfo(listBox1.SelectedItem.ToString());

            MessageBox.Show("Available Free Space: " +
                di.AvailableFreeSpace + "\n" +
                "Drive Format: " + di.DriveFormat + "\n" +
                "Drive Type: " + di.DriveType + "\n" +
                "Is Ready: " + di.IsReady + "\n" +
                "Name: " + di.Name + "\n" +
                "Root Directory: " + di.RootDirectory + "\n" +
                "Total Size: " + di.TotalSize + "\n" +
                "Total Free Space: " + di.TotalFreeSpace + "\n" +
                "Volume Label: " + di.VolumeLabel);
        }
    }
}
```

![](img/9fdff676649c44eb6299d9627f96c2c3_751_0.png)

第一步是使用 using 关键字引入 System.IO 命名空间。在 Form1_Load 事件中，你使用 DriveInfo 类获取系统上所有可用驱动器的列表。这是通过 DriveInfo 对象数组并使用 DriveInfo.GetDrives 方法填充该数组来完成的。然后使用 foreach 循环，你可以遍历找到的每个驱动器并用结果填充列表框。这将产生类似于图 24-14 所示的内容。

此表单允许最终用户从列表中选择一个驱动器。选择驱动器后，将出现一个包含该驱动器详细信息的消息框。图 24-14 显示了一台带有四个驱动器的计算机。选择其中几个驱动器将生成图 24-15 中集合显示的消息框。

![](img/9fdff676649c44eb6299d9627f96c2c3_751_1.png)

![](img/9fdff676649c44eb6299d9627f96c2c3_752_0.png)

从这里，你可以看到这些消息框提供了三个完全不同驱动器的详细信息。第一个，驱动器 C:\，是硬盘驱动器，消息框显示其驱动器类型为固定。第二个驱动器，驱动器 D:\，是 CD/DVD 驱动器。第三个驱动器，驱动器 E:\，是 USB 闪存盘，并标记为可移动驱动器类型。

## 文件安全

首次引入 .NET Framework 1.0/1.1 时，它没有提供一种轻松访问和处理文件、目录和注册表项访问控制列表 (ACL) 的方法。当时要做这些事情通常意味着需要进行一些 COM 互操作工作，因此还需要更高级的 ACL 操作编程知识。

.NET Framework 2.0 发布后情况发生了很大变化，它通过一个命名空间——System.Security.AccessControl，使处理 ACL 的过程变得容易得多。使用此命名空间，可以操作文件、注册表项、网络共享、Active Directory 对象等的安全设置。

### 从文件读取 ACL

作为使用 System.Security.AccessControl 的示例，本节将探讨如何处理文件和目录的 ACL。它首先介绍如何查看特定文件的 ACL。此示例在控制台应用程序中完成，如下所示：

```
using System;
using System.IO;
using System.Security.AccessControl;
using System.Security.Principal;

namespace ReadingACLs
{
    internal class Program
    {
        private static string myFilePath;

        private static void Main()
        {
            Console.Write("Provide full file path: ");
            myFilePath = Console.ReadLine();

            try
            {
                using (FileStream myFile =
                    new FileStream(myFilePath, FileMode.Open, FileAccess.Read))
                {
                    FileSecurity fileSec = myFile.GetAccessControl();
                    foreach (FileSystemAccessRule fileRule in
                        fileSec.GetAccessRules(true, true,
                            typeof(NTAccount)))
                    {
                        Console.WriteLine("{0} {1} {2} access for {3}",
                            myFilePath,
                            fileRule.AccessControlType ==
                            AccessControlType.Allow ?
                            "provides" : "denies",
                            fileRule.FileSystemRights,
                            fileRule.IdentityReference);
                    }
                }
            }
            catch
            {
                Console.WriteLine("Incorrect file path given!");
            }
            Console.ReadLine();
        }
    }
}
```

要使此示例正常工作，第一步是引用 System.Security.AccessControl 命名空间。这使你在程序后续部分可以访问 FileSecurity 和 FileSystemAccessRule 类。

检索指定文件并将其放入 FileStream 对象后，使用现在位于 File 对象上的 GetAccessControl 方法获取文件的 ACL。然后将 GetAccessControl 方法的此信息放入 FileSecurity 类中，该类对引用项具有访问权限。每个单独的访问权限随后由 FileSystemAccessRule 对象表示。这就是为什么使用 foreach 循环遍历在创建的 FileSecurity 对象中找到的所有访问权限的原因。

在根目录中使用简单文本文件运行此示例将产生类似于以下结果的内容。

```
Provide full file path: C:\Sample.txt
C:\Sample.txt provides FullControl access for BUILTIN\Administrators
C:\Sample.txt provides FullControl access for NT AUTHORITY\SYSTEM
C:\Sample.txt provides ReadAndExecute, Synchronize access for BUILTIN\Users
C:\Sample.txt provides ReadAndExecute, Synchronize access for NT AUTHORITY\Authenticated Users
```

### 从目录读取 ACL

读取目录（而非实际文件）的 ACL 信息与前面的示例差别不大，如下所示：

```
using System;
using System.IO;
using System.Security.AccessControl;
using System.Security.Principal;

namespace ConsoleApplication1
{
    internal class Program
    {
        private static string mentionedDir;

        private static void Main()
        {
            Console.Write("Provide full directory path: ");
            mentionedDir = Console.ReadLine();

            try
            {
                DirectoryInfo myDir = new DirectoryInfo(mentionedDir);

                if (myDir.Exists)
                {
                    DirectorySecurity myDirSec = myDir.GetAccessControl();

                    foreach (FileSystemAccessRule rule in
                        myDirSec.GetAccessRules(true, true,
                        typeof(NTAccount)))
                    {
                        Console.WriteLine("{0} {1} {2} access for {3}",
                            mentionedDir, rule.AccessControlType ==
                            AccessControlType.Allow
                            ? "provides" : "denies",
                            rule.FileSystemRights,
                            rule.IdentityReference);
                    }
                }
            }
            catch
            {
                Console.WriteLine("Incorrect directory provided!");
            }

            Console.ReadLine();
        }
    }
}
```

此示例的主要区别在于它使用 DirectoryInfo 类，该类现在还包含 GetAccessControl 方法以获取有关目录 ACL 的信息。在 Windows 8 上运行此示例将产生以下结果：

```
Provide full directory path: C:\Test
C:\Test provides FullControl for BUILTIN\Administrators
C:\Test provides FullControl for BUILTIN\Administrators
C:\Test provides FullControl for NT AUTHORITY\SYSTEM
C:\Test provides 268435456 access for NT AUTHORITY\SYSTEM
C:\Test provides ReadAndExecute, Synchronize access for BUILTIN\Users
C:\Test provides Modify, Synchronize access for
NT AUTHORITY\Authenticated Users
C:\Test provides -1610612946 access for NT AUTHORITY\Authenticated Users
```

在处理 ACL 时，你将了解的最后一件事是使用新的 System.Security.AccessControl 命名空间向文件的 ACL 添加和删除项。

