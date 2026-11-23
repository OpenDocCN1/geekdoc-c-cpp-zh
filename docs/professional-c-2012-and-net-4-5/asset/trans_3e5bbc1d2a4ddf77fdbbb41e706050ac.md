

下面的控制台输出显示了带有已提交事务的应用程序运行情况：

```
before the transaction, value: 1
before the transaction: student: Andrew Wilson
inside transaction, value: 2
Abort the Transaction (y/n)? n
outside of transaction, value: 2
outside of transaction, student: Ten SixtyNine
```

## 文件系统事务

您可以编写与 File 和 Registry 类配合使用的自定义持久资源管理器。基于文件的持久资源管理器可以复制原始文件，并将更改写入临时目录中的临时文件，以使更改持久化。在提交事务时，原始文件将被临时文件替换。自 Windows Vista 和 Windows Server 2008 起，就不再需要为文件和注册表编写自定义持久资源管理器。使用这些及后续操作系统，支持对文件系统和注册表进行多个事务。为此，有 Windows API 调用，例如 CreateFileTransacted、CopyFileTransacted、MoveFileTransacted 和 DeleteFileTransacted 等。这些 API 调用的共同点是，它们需要将事务句柄作为参数传递；它们不支持环境事务。事务性 API 调用从 .NET 4.5 开始不可用，但您可以使用平台调用创建自定义包装器。

注意：平台调用在第 23 章“互操作”中有更详细的介绍。

示例应用程序包装了本机方法 CreateFileTransacted，用于从 .NET 应用程序创建事务性文件流。

调用本机方法时，必须将本机方法的参数映射到 .NET 数据类型。出于安全考虑，使用基类 SafeHandle 来映射本机 HANDLE 类型。SafeHandle 是一种抽象类型，用于包装操作系统句柄并支持句柄资源的关键终结化。根据句柄允许的值，可以使用派生类 SafeHandleMinusOneIsInvalid 和 SafeHandleZeroOrMinusOneIsInvalid 来包装本机句柄。SafeFileHandle 本身派生自 SafeHandleZeroOrMinusOneIsInvalid。要将句柄映射到事务，定义了类 SafeTransactionHandle（代码文件 FileSystemTransactions/SafeTransactionHandle.cs）：

```
using System;
using System.Runtime.Versioning;
using System.Security.Permissions;
using Microsoft.Win32.SafeHandles;

namespace Wrox.ProCSharp.Transactions
{
    [SecurityCritical]
    internal sealed class SafeTransactionHandle:
        SafeHandleZeroOrMinusOneIsInvalid
    {
        private SafeTransactionHandle()
            : base(true) { }

        public SafeTransactionHandle(IntPtr preexistingHandle,
            bool ownsHandle)
            : base(ownsHandle)
        {
            SetHandle(preexistingHandle);
        }

        [ResourceExposure(ResourceScope.Machine)]
        [ResourceConsumption(ResourceScope.Machine)]
        protected override bool ReleaseHandle()
        {
            return NativeMethods.CloseHandle(handle);
        }
    }
}
```

从 .NET 使用的所有本机方法都在此处显示的类 NativeMethods 中定义。对于示例，所需的本机 API 是 CreateFileTransacted 和 CloseHandle，它们定义为类的静态成员。这些方法声明为 extern，因为没有 C# 实现。相反，实现位于由属性 DllImport 定义的本机 DLL 中。这两种方法都可以在本机 DLL kernel32.dll 中找到。通过方法声明，Windows API 调用中定义的参数映射到 .NET 数据类型。参数 txHandle 表示事务句柄，类型为先前定义的 SafeTransactionHandle（代码文件 FileSystemTransactions/NativeMethods.cs）：

```
using System;
using System.Runtime.ConstrainedExecution;
using System.Runtime.InteropServices;
using System.Runtime.Versioning;
using Microsoft.Win32.SafeHandles;

namespace Wrox.ProCSharp.Transactions
{
   internal static class NativeMethods
   {
      [DllImport("Kernel32.dll",
         CallingConvention = CallingConvention.StdCall,
         CharSet = CharSet.Unicode)]
      internal static extern SafeFileHandle CreateFileTransacted(
         string lpFileName,
         uint dwDesiredAccess,
         uint dwShareMode,
         IntPtr lpSecurityAttributes,
         uint dwCreationDisposition,
         uint dwFlagsAndAttributes,
         IntPtr hTemplateFile,
         SafeTransactionHandle txHandle,
         IntPtr miniVersion);
      [DllImport("Kernel32.dll", SetLastError = true)]
      [ResourceExposure(ResourceScope.Machine)]
      [ReliabilityContract(Consistency.WillNotCorruptState, Cer.Success)]
      [return: MarshalAs(UnmanagedType.Bool)]
      internal static extern bool CloseHandle(IntPtr handle);
   }
}
```

接口 IKernelTransaction 用于获取事务句柄并将其传递给事务性 Windows API 调用。这是一个 COM 接口，必须使用 COM 互操作属性将其包装到 .NET 中，如所示。属性 GUID 必须与接口定义中使用的标识符完全一致，因为这是 COM 接口定义中使用的标识符（代码文件 FileSystemTransactions/IKernelTransaction.cs）：

```
using System;
using System.Runtime.InteropServices;

namespace Wrox.ProCSharp.Transactions
{
    [ComImport]
    [Guid("794724D2-AB95-4006-B0EF-B7570C3E2231")]
    [InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    internal interface IKernelTransaction
    {
        void GetHandle(out SafeTransactionHandle txHandle);
    }
}
```

最后，类 TransactedFile 是 .NET 应用程序将使用的类。该类定义了方法 GetTransactedFileStream，该方法要求文件名作为参数并返回 System.IO.FileStream。返回的流是一个普通的 .NET 流；它只是引用事务性文件。通过实现 TransactionInterop.GetDtCTransaction 创建指向作为参数传递给 GetDtCTransaction 的环境事务的 IKernelTransaction 接口指针。使用接口 IKernelTransaction，创建类型为 SafeTransactionHandle 的句柄。然后将此句柄传递给包装的 API NativeMethods.CreateFileTransacted。使用返回的文件句柄，创建新的 FileStream 实例并将其返回给调用者（代码文件 FileSystemTransactions/TransactedFile.cs）：

```
using System;
using System.IO;
using System.Security.Permissions;
using System.Transactions;
using Microsoft.Win32.SafeHandles;

namespace Wrox.ProCSharp.Transactions
{
    public static class TransactedFile
    {
        internal const short FILE_ATTRIBUTE_NORMAL = 0x80;
        internal const short INVALID_HANDLE_VALUE = -1;
        internal const uint GENERIC_READ = 0x80000000;
        internal const uint GENERIC_WRITE = 0x40000000;
        internal const uint CREATE_NEW = 1;
        internal const uint CREATE_ALWAYS = 2;
        internal const uint OPEN_ALWAYS = 3;

        [FileIOPermission(SecurityAction.Demand, Unrestricted=true)]
        public static FileStream GetTransactedFileStream(string fileName)
        {
            IKernelTransaction ktx = (IKernelTransaction)
                TransactionInterop.GetDtCTransaction(Transaction.Current);

            SafeTransactionHandle txHandle;
            ktx.GetHandle(out txHandle);

            SafeFileHandle fileHandle = NativeMethods.CreateFileTransacted(
                fileName, GENERIC_WRITE, 0, FILE_ATTRIBUTE_NORMAL,
                IntPtr.Zero, CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL,
                txHandle, IntPtr.Zero, IntPtr.Zero);

            return new FileStream(fileHandle, FileAccess.Write);
        }
    }
}
```

现在，从 .NET 代码使用事务性 API 非常简单。您可以使用 TransactionScope 类创建环境事务，并在环境事务范围的上下文中使用 TransactedFile 类。如果事务中止，则不会写入文件。如果事务提交，则可以在临时目录中找到文件（代码文件 Windows8Transactions/Program.cs）：

```
using System;
using System.IO;
using System.Transactions;

namespace Wrox.ProCSharp.Transactions
{
   class Program
   {
      static void Main()
      {
         using (var scope = new TransactionScope())
         {
            FileStream stream = TransactedFile.GetTransactedFileStream(
               "sample.txt");

            var writer = new StreamWriter(stream);
            writer.WriteLine("Write a transactional file");
            writer.Close();

            if (Utilities.AbortTx())
               scope.Complete();
         }
      }
   }
}
```

现在，您可以在同一事务中使用数据库、易失性资源和文件。

## 摘要

在本章中，您学习了事务的属性以及如何使用 System.Transactions 命名空间中的类来创建和管理事务。

事务使用 ACID 属性进行描述：原子性、一致性、隔离性和持久性。并非所有这些属性始终都需要，正如您所见，易失性资源不支持持久性，但具有隔离性选项。

处理事务的最简单方法是创建环境事务并使用 TransactionScope 类。环境事务对于使用 ADO.NET 数据适配器和 ADO.NET 实体框架非常有用，对于这些，您通常不需要显式打开和关闭数据库连接。ADO.NET 在第 32 章中介绍。实体框架在第 35 章“ADO.NET 实体框架”中解释。

在多个线程中使用同一事务时，可以使用 DependentTransaction 类创建对另一事务的依赖。通过登记实现接口 IEnlistmentNotification 的资源管理器，可以创建参与事务的自定义资源。

最后，您已经了解了如何使用 .NET Framework 和 C# 使用文件系统事务。

在下一章中，您可以学习如何使用 System.Net 命名空间实现不同系统之间的通信。

