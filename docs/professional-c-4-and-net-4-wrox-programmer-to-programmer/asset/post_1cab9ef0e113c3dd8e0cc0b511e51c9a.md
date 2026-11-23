
The assemblies of the pipeline are not just loaded dynamically to get all the information about the add-in using reflection. With many add-ins, this would increase the startup time of the hosting application. Instead, MAF uses a cache with information about the pipeline components. The cache is created by the program installing the add-in or by the hosting application if the hosting application has write access to the directory of the pipeline.

The cache information about the pipeline components is created by invoking methods of the AddInStore class. The method Update() finds new add-ins that are not already listed in the store files. The Rebuild() method rebuilds the complete binary store file with information about the add-ins.

| ADDINSTORE MEMBERS | DESCRIPTION |
| :--- | :--- |
| Rebuild() RebuildAddIns() | The Rebuild() method rebuilds the cache for all components of the pipeline. If the add-ins are stored in a different directory, the method RebuildAddIns() can be used to rebuild the cache of the add-ins. |
| Update() UpdateAddIns() | While the Rebuild() method rebuilds the complete cache of the pipeline, the Update method just updates the cache with information about new pipeline components. The UpdateAddIns() method updates the cache of the add-ins only. |
| FindAddIn() FindAddIns() | These methods are used to find add-ins by using the cache. The method FindAddIns() returns a collection of all add-ins that match the host view. The FindAddIn() method returns a specific add-in. |

## Activation and Isolation

The FindAddIns() method of the AddInStore class returns a collection of AddInToken objects that represent an add-in. With the AddInToken class, you can access information about the add-in, such as its name, description, publisher, and version. You can activate the add-in by using the Activate() method.

| ADDINTOKEN MEMBERS | DESCRIPTION |
| :--- | :--- |
| Name | The Name, Publisher, Version, and Description properties of the AddInToken class return information about an add-in that was assigned to the add-in with the attribute AddInAttribute. |
| Publisher | |
| Version | |
| Description | |
| AssemblyName | AssemblyName returns the name of the assembly that contains the add-in. |
| EnableDirectConnect | With the property EnableDirectConnect, you can set a value to indicate that the host should directly connect to the add-in instead of using the components of the pipeline. This is only possible if the add-in and the host are running in the same application domain, and the types of the add-in view and the host view are the same. With this, it is still required that all components of the pipeline exist. |
| QualificationData | The add-in can claim appdomain and security requirements with the attribute QualificationDataAttribute. The requirements for security and isolations are stored in the property QualificationData ("Isolation", "NewAppDomain") means that the add-in must be hosted in a new process. You can read this information from the AddInToken to activate the add-in with the specified requirements. In addition to appdomain and security requirements, you can use this attribute to pass custom information through the pipeline. |
| Activate() | The add-in is activated with the Activate() method. With parameters of this method, you can define if the add-in should be loaded inside a new application domain or a new process. You can also define what permissions the add-in gets. |

One add-in can break the complete application. You may have seen Internet Explorer crash because of a failing add-in. Depending on the application type and the add-in type, you can avoid this by letting the add-in run within a different application domain or within a different process. MAF gives you several options here. You can activate the add-in in a new application domain or a new process. The new application domain might also have restricted permissions.

The Activate() method of the AddInToken class has several overloads where you can pass the environment into which the add-in should be loaded. The different options are listed in the following table.

| PARAMETERS OF ADDINTOKEN.ACTIVATE() | DESCRIPTION |
|---|---|
| AppDomain | You can pass a new application domain into which the add-in should be loaded. This way, you can make it independent of the host application, and it can also be unloaded with the application domain. |
| AddInSecurityLevel | If the add-in should run with different security levels, you can pass a value of the AddInSecurityLevel enumeration. Possible values are Internet, Intranet, FullTrust, and Host. |
| PermissionSet | If the predefined security levels are not specific enough, you can assign a PermissionSet to the appdomain of the add-in. |
| AddInProcess | Add-ins can also run within a different process from that of the hosting application. You can pass a new AddInProcess to the Activate() method. The new process can shut down if all add-ins are unloaded, or it can keep running. This is an option that you can set with the property KeepAlive. |
| AddInEnvironment | Passing an AddInEnvironment object is another option for defining the application environment where the add-in should be loaded. With the constructor of AddInEnvironment, you can pass an AppDomain object. You can also get an existing AddInEnvironment of an add-in with the AddInEnvironment property of the AddInController class. |

> Application domains are explained in Chapter 18, “Assemblies.”

The type of application may restrict the choices you have. WPF add-ins currently do not support crossing processes. With Windows Forms, it is not possible to have Windows controls connected across different application domains.

Let’s get into the steps of the pipeline when the Activate() method of an AddInToken is invoked:

- 1. The application domain is created with the permissions specified.
- 2. The assembly of the add-in is loaded into the new application domain with the Assembly.LoadFrom() method.
- 3. The default constructor of the add-in is invoked by using reflection. Because the add-in derives from the base class that is defined with the add-in view, the assembly of the view is loaded as well.
- 4. An instance of the add-in side adapter is constructed. The instance of the add-in is passed to the constructor of the adapter, so the adapter can connect the contract to the add-in. The add-in adapter derives from the base class MarshalByRefObject, so it can be invoked across application domains.
- 5. The activation code returns a proxy to the add-in side adapter to the application domain of the hosting application. Because the add-in adapter implements the contract interface, the proxy contains methods and properties of the contract interface.
- 6. An instance of the host side adapter is constructed in the application domain of the hosting application. The proxy of the add-in side adapter is passed to the constructor. The activation finds the type of host-side adapter from the add-in token. The host-side adapter is returned to the hosting application.

## Contracts

Contracts define the boundary between the host side and the add-in side of the MAF architecture. Contracts are defined with an interface that must be derived from the base interface IContract. The contract should be well thought out in that it supports flexible add-in scenarios as needed.

Contracts are not reversible and may not be changed so that previous add-in implementations can still run in newer hosts. New versions are created by defining a new contract.

There is some restriction on the types that you can use with the contract. The restriction exists because of versioning issues and also because application domains are crossed from the hosting application to the add-in. The types need to be safe and versionable, and able to pass it across the boundaries (application domain or cross-process) to pass it between hosts and add-ins.

Possible types that can be passed with a contract are:

- Primitive types
- Other contracts
- Serializable system types
- Simple serializable custom types. These custom types can consist of primitive types or contracts and may not have an implementation.

The members of the IContract interface are explained in the following table.

| ICONTRACT MEMBERS | DESCRIPTION |
|---|---|
| QueryContract() | With QueryContract() it is possible to query a contract to verify if another contract is implemented as well. An add-in can support several contracts. |
| RemoteToString() | The parameter of QueryContract() requires a string representation of the contract. RemoteToString() returns a string representation of the current contract. |
| AcquireLifetimeToken() RevokeLifetimeToken() | The client invokes AcquireLifetimeToken() to keep a reference to the contract. AcquireLifetimeToken() increments a reference count. RevokeLifetimeToken() decrements a reference count. |
| RemoteEquals() | RemoteEquals() can be used to compare two contract references. |

Contract interfaces are defined in the namespaces System.AddIn.Contract, System.AddIn.Contract.Collections, and System.AddIn.Contract.Automation. The following table lists contract interfaces that you can use with a contract.

| CONTRACT | DESCRIPTION |
|---|---|
| IListContract<T> | The IListContract<T> can be used to return a list of contracts. |
| IEnumeratorContract<T> | The IEnumeratorContract<T> is used to enumerate the elements of a IListContract<T>. |
| IServiceProviderContract | An add-in can offer services for other add-ins. Add-ins that offer services are known as service providers and implement the interface IServiceProviderContract. With the method QueryService() an add-in implementing this interface can be queried for services offered. |
