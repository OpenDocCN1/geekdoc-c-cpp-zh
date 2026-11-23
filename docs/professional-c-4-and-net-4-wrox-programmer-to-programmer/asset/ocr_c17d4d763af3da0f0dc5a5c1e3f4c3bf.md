The class ContractHandle is used in the host-side adapter to add a reference count to the add-in. The members of this class are explained in the following table.

| CONTRACTHANDLE MEMBERS | DESCRIPTION |
| :--- | :--- |
| Contract | In the construction of the ContractHandle class, an object implementing IContract can be assigned to keep a reference to it. The Contract property returns this object. |
| Dispose() | The Dispose() method can be called instead of waiting for the garbage collector to do the finalization to revoke the lifetime token. |
| AppDomainOwner() | AppDomainOwner() is a static method of the ContractHandle class that returns the add-in adapter if it owns the application domain that is passed with the method. |
| ContractOwnsAppDomain() | With the static method ContractOwnsAppDomain(), you can verify if the specified contract is an owner of the application domain. Thus, the application domain gets unloaded when the contract is disposed of. |

# Versioning

Versioning is a very big issue with add-ins. The host application is developed further, as are the add-ins. One requirement for an add-in is that it should be possible that a new version of the host application can still load old versions of add-ins. This should work in the other direction as well: older hosts should run newer versions of add-ins. But what if the contract changes?

System.AddIn is completely independent from the implementation of the host application and add-ins. This is done with a pipeline concept that consists of seven parts.

# ADD-IN SAMPLE

Let's start a simple sample of a hosting application that can load calculator add-ins. The add-ins can support different calculation operations that are offered by other add-ins.

You need to create a solution with six library projects and one console application. The projects of the sample application are listed in the following table. The table lists the assemblies that need to be referenced. With the references to the other projects within the solution, you need to set the property Copy Local to False, so that the assembly does not get copied. One exception is the HostApp console project, which needs a reference to the HostView project. This assembly needs to be copied so that it can be found from the host application. Also, you need to change the output path of the generated assemblies so that the assemblies are copied to the correct directories of the pipeline.

| PROJECT | REFERENCES | OUTPUT PATH | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| CalcContract | System.AddIn.Contract | .\Pipeline\Contracts\ | This assembly contains the contract for communication with the add-in. The contract is defined with an interface. |
| CalcView | System.AddIn | .\Pipeline\AddInViews\ | The CalcView assembly contains an abstract class that is derived from the add-in. This is the add-in side of the contract. |
| CalcAddIn | System.AddIn CalcView | .\Pipeline\AddIns\CalcAddIn\ | CalcAddIn is the add-in project that references the add-in view assembly. This assembly contains the implementation of the add-in. |