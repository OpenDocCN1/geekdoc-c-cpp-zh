
| CONTRACT | DESCRIPTION |
| :--- | :--- |
| IProfferServiceContract | IProfferServiceContract is the interface offered by a service provider in conjunction with IServiceProviderContract. IProfferServiceContract defines the methods ProfferService() and RevokeService(). ProfferService() adds an IServiceProviderContract to the services offered, RevokeService() removes it. |
| INativeHandleContract | This interface provides access to native window handles with the GetHandle() method. This contract is used with WPF hosts to use WPF add-ins. |

## Lifetime

How long does an add-in need to be loaded? How long is it used? When is it possible to unload the application domain? There are several options to resolve this. One option is to use reference counts. Every use of the add-in increments the reference count. If the reference count decrements to zero, the add-in can be unloaded. Another option is to use the garbage collector. If the garbage collector runs, and there's no more reference to an object, the object is the target of garbage collection. .NET Remoting is using a leasing mechanism and a sponsor to keep objects alive. As soon as the leasing time ends, sponsors are asked if the object should stay alive.

> Application domains are explained in Chapter 18, "Assemblies."

With add-ins, there's a specific issue for unloading add-ins because they can run in different application domains and also in different processes. The garbage collector cannot work across different processes. MAF is using a mixed model for lifetime management. Within a single application domain, garbage collection is used. Within the pipeline, an implicit sponsorship is used, but reference counting is available from the outside to control to the sponsor.

Let's consider a scenario where the add-in is loaded into a different application domain. Within the host application, the garbage collector cleans up the host view and the host side adapter when the reference is not needed anymore. For the add-in side, the contract defines the methods AcquireLifetimeToken() and RevokeLifetimeToken() to increment and decrement the reference count of the sponsor. These methods do not just increment and decrement a value, which could lead to the release of an object too early if one party called the revoke method too often. Instead, AcquireLifetimeToken() returns an identifier for the lifetime token, and this identifier must be used to invoke the RevokeLifetimeToken() method. So these methods are always called in pairs.

Usually you do not have to deal with invoking the AcquireLifetimeToken() and RevokeLifetimeToken() methods. Instead, you can use the ContractHandle class, which invokes AcquireLifetimeToken() in the constructor and RevokeLifetimeToken() in the finalizer.

> The finalizer is explained in Chapter 13, "Memory Management and Pointers."

In scenarios where the add-in is loaded in a new application domain, it is possible to get rid of the loaded code when the add-in is not needed anymore. MAF uses a simple model to designate one add-in as the owner of the application domain to unload the application domain if the add-in is not needed anymore. An add-in is the owner of the application domain if the application domain is created when the add-in is activated. The application domain is not unloaded automatically if it was created previously.

The class ContractHandle is used in the host-side adapter to add a reference count to the add-in. The members of this class are explained in the following table.

| CONTRACTHANDLE MEMBERS | DESCRIPTION |
| :--- | :--- |
| Contract | In the construction of the ContractHandle class, an object implementing IContract can be assigned to keep a reference to it. The Contract property returns this object. |
| Dispose() | The Dispose() method can be called instead of waiting for the garbage collector to do the finalization to revoke the lifetime token. |
| AppDomainOwner() | AppDomainOwner() is a static method of the ContractHandle class that returns the add-in adapter if it owns the application domain that is passed with the method. |
| ContractOwnsAppDomain() | With the static method ContractOwnsAppDomain(), you can verify if the specified contract is an owner of the application domain. Thus, the application domain gets unloaded when the contract is disposed of. |

## Versioning

Versioning is a very big issue with add-ins. The host application is developed further, as are the add-ins. One requirement for an add-in is that it should be possible that a new version of the host application can still load old versions of add-ins. This should work in the other direction as well: older hosts should run newer versions of add-ins. But what if the contract changes?

System.AddIn is completely independent from the implementation of the host application and add-ins. This is done with a pipeline concept that consists of seven parts.

## ADD-IN SAMPLE

Let's start a simple sample of a hosting application that can load calculator add-ins. The add-ins can support different calculation operations that are offered by other add-ins.

You need to create a solution with six library projects and one console application. The projects of the sample application are listed in the following table. The table lists the assemblies that need to be referenced. With the references to the other projects within the solution, you need to set the property Copy Local to False, so that the assembly does not get copied. One exception is the HostApp console project, which needs a reference to the HostView project. This assembly needs to be copied so that it can be found from the host application. Also, you need to change the output path of the generated assemblies so that the assemblies are copied to the correct directories of the pipeline.

| PROJECT | REFERENCES | OUTPUT PATH | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| CalcContract | System.AddIn.Contract | .\Pipeline\Contracts\ | This assembly contains the contract for communication with the add-in. The contract is defined with an interface. |
| CalcView | System.AddIn | .\Pipeline\AddInViews\ | The CalcView assembly contains an abstract class that is derived from the add-in. This is the add-in side of the contract. |
| CalcAddIn | System.AddIn<br>CalcView | .\Pipeline\AddIns\CalcAddIn\ | CalcAddIn is the add-in project that references the add-in view assembly. This assembly contains the implementation of the add-in. |
| CalcAddInAdapter | System.AddIn<br>System.AddIn.Contract<br>CalcView | .\Pipeline\AddInSideAdapters\ | CalcAddInAdapter connects the add-in view and the contract assembly and maps the contract to the add-in view. |
| HostView | CalcContract | | The assembly containing the abstract class of the host view does not need to reference any add-in assembly and also does not have a reference to another project in the solution. |
| HostAdapter | System.AddIn<br>System.AddIn.Contract<br>HostView<br>CalcContract | .\Pipeline\HostSideAdapters\ | The host adapter maps the host view to the contract. Thus, it needs to reference both of these projects. |
| HostApp | System.AddIn<br>HostView | | The hosting application activates the add-in. |

## Add-In Contract

Let's start by implementing the contract assembly. Contract assemblies contain a contract interface that defines the protocol for communication between the host and the add-in.

With the following code, you can see the contract defined for the calculator sample application. The application defines a contract with the methods GetOperations() and Operate(), GetOperations() returns a list of mathematical operations supported by the calculator add-in. An operation is defined by the interface IOperationContract that is a contract by itself. OperationContract defines the read-only properties Name and NumberOperands.

The Operate() method invokes the operation within the add-in and requires an operation defined by the IOperation interface and the operands with a double array. With this contract it is possible that the add-in supports any operations that require any number of double operands and returns one double. The attribute AddInContract is used by the AddInStore to build the cache. The AddInContract attribute marks the class as an add-in in contract interface.

> The contract uses here functions similarly to the contract for the add-ins in Chapter 28, “Managed Extensibility Framework.” However, MEF contracts don’t have the same requirements that MAF contracts have. MAF contracts are very restrictive because of the appdomain and process boundaries between the host and the add-in. However, the MEF architecture does not use different appdomains.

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
