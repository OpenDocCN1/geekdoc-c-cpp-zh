

| CONTRACT | DESCRIPTION |
| :--- | :--- |
| IProfferServiceContract | IProfferServiceContract 是服务提供商与 IServiceProviderContract 共同提供的接口。IProfferServiceContract 定义了 ProfferService() 和 RevokeService() 方法。ProfferService() 将 IServiceProviderContract 添加到所提供的服务中，RevokeService() 将其移除。 |
| INativeHandleContract | 此接口通过 GetHandle() 方法提供对本机窗口句柄的访问。此合约用于 WPF 主机以使用 WPF 加载项。 |

## 生命周期

加载项需要加载多长时间？它被使用多长时间？何时可以卸载应用程序域？有几种选项可以解决这个问题。一种选项是使用引用计数。每次使用加载项都会递增引用计数。如果引用计数递减到零，则可以卸载加载项。另一种选项是使用垃圾回收器。如果垃圾回收器运行，并且不再有对某个对象的引用，则该对象是垃圾回收的目标。.NET Remoting 使用租约机制和赞助者来保持对象存活。一旦租约时间结束，就会询问赞助者对象是否应保持存活。

> 应用程序域在第 18 章“程序集”中进行说明。

对于加载项，卸载加载项存在一个特定问题，因为它们可以在不同的应用程序域中运行，也可以在不同的进程中运行。垃圾回收器无法跨不同进程工作。MAF 使用混合模型进行生命周期管理。在单个应用程序域内，使用垃圾回收。在管道内，使用隐式赞助，但外部可用引用计数来控制赞助者。

让我们考虑一个场景，其中加载项被加载到不同的应用程序域中。在主机应用程序中，当不再需要引用时，垃圾回收器会清理主机视图和主机侧适配器。对于加载项侧，合约定义了 AcquireLifetimeToken() 和 RevokeLifetimeToken() 方法，用于递增和递减赞助者的引用计数。这些方法不仅仅是递增和递减一个值，如果一方调用撤销方法过于频繁，可能会导致对象过早释放。相反，AcquireLifetimeToken() 返回生存期令牌的标识符，并且必须使用该标识符来调用 RevokeLifetimeToken() 方法。因此，这些方法始终成对调用。

通常您不需要处理调用 AcquireLifetimeToken() 和 RevokeLifetimeToken() 方法。相反，您可以使用 ContractHandle 类，该类在构造函数中调用 AcquireLifetimeToken()，在终结器中调用 RevokeLifetimeToken()。

> 终结器在第 13 章“内存管理和指针”中进行说明。

在加载项在新应用程序域中加载的场景中，当不再需要加载项时，可以摆脱已加载的代码。MAF 使用一个简单模型来指定一个加载项作为应用程序域的所有者，以便在不再需要加载项时卸载应用程序域。如果在加载项激活时创建了应用程序域，则该加载项是应用程序域的所有者。如果应用程序域之前已创建，则不会自动卸载它。

ContractHandle 类在主机侧适配器中用于为加载项添加引用计数。此类的成员在以下表格中说明。

| CONTRACTHANDLE MEMBERS | DESCRIPTION |
| :--- | :--- |
| Contract | 在构造 ContractHandle 类时，可以分配实现 IContract 的对象以保留对其的引用。Contract 属性返回此对象。 |
| Dispose() | 可以调用 Dispose() 方法，而无需等待垃圾回收器执行终结化来撤销生存期令牌。 |
| AppDomainOwner() | AppDomainOwner() 是 ContractHandle 类的静态方法，如果传递给该方法的应用程序域由加载项适配器拥有，则返回该加载项适配器。 |
| ContractOwnsAppDomain() | 使用静态方法 ContractOwnsAppDomain()，可以验证指定的合约是否是应用程序域的所有者。因此，当合约被释放时，应用程序域会被卸载。 |

## 版本控制

版本控制是加载项的一个非常重大的问题。主机应用程序在不断开发，加载项也是如此。加载项的一个要求是，新版本的主机应用程序仍然可以加载旧版本的加载项。这在相反方向也应适用：旧版主机应能运行新版本的加载项。但是，如果合约发生变化怎么办？

System.AddIn 与主机应用程序和加载项的实现完全独立。这是通过由七部分组成的管道概念实现的。

## 加载项示例

让我们开始一个简单的示例，构建一个可以加载计算器加载项的托管应用程序。加载项可以支持由其他加载项提供的不同计算操作。

您需要创建一个包含六个库项目和一个控制台应用程序的解决方案。示例应用程序的项目在以下表格中列出。表格列出了需要引用的程序集。对于解决方案中对其他项目的引用，您需要将 Copy Local 属性设置为 False，以便不复制程序集。一个例外是 HostApp 控制台项目，它需要引用 HostView 项目。此程序集需要被复制，以便主机应用程序可以找到它。此外，您需要更改生成程序集的输出路径，以便程序集被复制到管道的正确目录中。

| PROJECT | REFERENCES | OUTPUT PATH | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| CalcContract | System.AddIn.Contract | .\Pipeline\Contracts\ | 此程序集包含与加载项通信的合约。合约通过接口定义。 |
| CalcView | System.AddIn | .\Pipeline\AddInViews\ | CalcView 程序集包含一个派生自加载项的抽象类。这是合约的加载项侧。 |
| CalcAddIn | System.AddIn<br>CalcView | .\Pipeline\AddIns\CalcAddIn\ | CalcAddIn 是引用加载项视图程序集的加载项项目。此程序集包含加载项的实现。 |
| CalcAddInAdapter | System.AddIn<br>System.AddIn.Contract<br>CalcView | .\Pipeline\AddInSideAdapters\ | CalcAddInAdapter 连接加载项视图和合约程序集，并将合约映射到加载项视图。 |
| HostView | CalcContract | | 包含主机视图抽象类的程序集不需要引用任何加载项程序集，也没有对解决方案中另一个项目的引用。 |
| HostAdapter | System.AddIn<br>System.AddIn.Contract<br>HostView<br>CalcContract | .\Pipeline\HostSideAdapters\ | 主机适配器将主机视图映射到合约。因此，它需要引用这两个项目。 |
| HostApp | System.AddIn<br>HostView | | 托管应用程序激活加载项。 |

## 加载项合约

让我们先实现合约程序集。合约程序集包含一个合约接口，用于定义主机与加载项之间通信的协议。

通过以下代码，您可以看到为计算器示例应用程序定义的合约。该应用程序定义了带有 GetOperations() 和 Operate() 方法的合约，GetOperations() 返回计算器加载项支持的数学操作列表。一个操作由 IOperationContract 接口定义，该接口本身就是一个合约。OperationContract 定义了只读属性 Name 和 NumberOperands。

Operate() 方法在加载项内部调用操作，并需要一个由 IOperation 接口定义的操作以及带有 double 数组的操作数。使用此合约，加载项可以支持任何需要任意数量 double 操作数并返回一个 double 的操作。AddInContract 特性由 AddInStore 用于构建缓存。AddInContract 特性将类标记为合约接口中的加载项。

> 此处使用的合约与第 28 章“Managed Extensibility Framework”中加载项的合约功能类似。但是，MEF 合约不具有 MAF 合约的相同要求。MAF 合约非常严格，因为主机和加载项之间存在应用程序域和进程边界。但是，MEF 架构不使用不同的应用程序域。

```
using System.AddIn.Contract;
using System.AddIn.Pipeline;
namespace Wrox.ProSharp.MAF
{
    [AddInContract]
    public interface ICalculatorContract : IContract
    {
        IListContract<IOperationContract> GetOperations();
        Double Operate(IOperationContract operation, Double[] operands);
    }
}
```

