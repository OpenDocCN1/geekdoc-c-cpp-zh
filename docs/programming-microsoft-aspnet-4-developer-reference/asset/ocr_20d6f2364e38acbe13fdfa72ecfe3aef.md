| Name | Class | Storage Medium |
|---|---|---|
| InProc | InProcSessionStateStore | Stores data as live objects in the ASP.NET Cache. |
| StateServer | OutOfProcSessionStateStore | Stores data as serialized objects to the memory of a Windows service named aspnet_state.exe. |
| SQLServer | SqlSessionStateStore | Stores data as serialized objects into a SQL Server database. |

You can write your own state provider class that uses the storage medium of your choice.
Note that the default state providers also make use of various helper classes to move data
around. In your custom provider, you can replace these classes too, or just stick to the
standard ones.

# Defining the Session State Store

A state provider (also often referred to as a session state store) is a class that inherits from
SessionStateStoreProviderBase. The main methods of the interface are listed in Table 17-12.

| Method | Description |
|---|---|
| CreateNewStoreData | Creates an object to contain the data of a new session. It should
return an object of type SessionStateStoreData. |
| CreateUninitializedItem | Creates a new and uninitialized session in the data source. The
method is called when an expired session is requested in a cookieless
session state. In this case, the module has to generate a new
session ID. The session item created by the method prevents the
next request with the newly generated session ID from being
mistaken for a request directed at an expired session. |
| Dispose | Releases all resources (other than memory) used by the state
provider. |
| EndRequest | Called by the default session state module when it begins to handle
the EndRequest event. |
| GetItem | Returns the session item matching the specified ID from the data
store. The session item selected is locked for read. The method
serves requests from applications that use a read-only session state. |
| GetItemExclusive | Returns the session item matching the specified ID from the data
store and locks it for writing. It's used for requests originated by
applications that use a read-write session state. |
| Initialize | Inherited from the base provider class, performs one-off
initialization. |
| InitializeRequest | Called by the default session state module when it begins to handle
the AcquireRequestState event. |
| ReleaseItemExclusive | Unlocks a session item that was previously locked by a call to the
GetItemExclusive method. |