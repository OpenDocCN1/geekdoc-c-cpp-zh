6. An instance of the host side adapter is constructed in the application domain of the hosting application. The proxy of the add-in side adapter is passed to the constructor. The activation finds the type of host-side adapter from the add-in token. The host-side adapter is returned to the hosting application.

# Contracts

Contracts define the boundary between the host side and the add-in side of the MAF architecture. Contracts are defined with an interface that must be derived from the base interface IContract. The contract should be well thought out in that it supports flexible add-in scenarios as needed.

Contracts are not reversible and may not be changed so that previous add-in implementations can still run in newer hosts. New versions are created by defining a new contract.

There is some restriction on the types that you can use with the contract. The restriction exists because of versioning issues and also because application domains are crossed from the hosting application to the add-in. The types need to be safe and versionable, and able to pass it across the boundaries (application domain or cross-process) to pass it between hosts and add-ins.

Possible types that can be passed with a contract are:

+   > Primitive types
+   > Other contracts
+   > Serializable system types
+   > Simple serializable custom types. These custom types can consist of primitive types or contracts and may not have an implementation.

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
| IEnumaratorContract<T> | The IEnumaratorContract<T> is used to enumerate the elements of a IListContract<T>. |
| IServiceProviderContract | An add-in can offer services for other add-ins. Add-ins that offer services are known as service providers and implement the interface IServiceProviderContract. With the method QueryService() an add-in implementing this interface can be queried for services offered. |