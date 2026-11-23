# TABLE 8.4: Synchronization Errors

| ConflictType | Meaning |
| :--- | :--- |
| ClientDeleteServerUpdate | The client deleted a row that the server updated |
| ClientInsertServerInsert | The client and server both inserted a row that has the same primary key value |
| ClientUpdateServerDelete | The server deleted a row that the client updated |
| ClientUpdateServerUpdate | The client and the server updated the same row |

Note that ClientDeleteServerDelete is not an error. Any scenario in which the client wanted the row deleted and the row is deleted is not an error. The fact that the row was already deleted, and may have had different values in it from what the client thought it had, does not matter.

We start with the SyncAgent object; the object whose Synchronize method executes and monitors the entire synchronization. The SyncAgent object holds references to two SyncProvider objects: one that it uses to communicate with the server and one that it uses to communicate with the client. In our application, one is a SQL Server 2005 provider and one is a SQL Server CE provider. During synchronization, whenever a row cannot be inserted, updated, or deleted, at either the client or the server, because of a currency conflict, the appropriate provider raises an ApplyChangeFailed event. To process conflicts, we need to handle that event in our application. To illustrate, we will detect failures that occur at the client; highly similar code would be used to detect server-side failures.

It is the SyncAgent's LocalProvider property object that will raise the ApplyChangeFailed event. To make this event visible to IntelliSense, we need to cast the LocalProvider to the specific class of provider that will reside in the property at runtime; normally either SqlCeClientSyncProvider or DbServerClientSyncProvider. Thus, our event signup code is:

```
((SqlCeClientSyncProvider)
(syncAgent.LocalProvider))
.ApplyChangeFailed +=
new EventHandler
<ApplyChangeFailedEventArgs>
(FormData_ApplyChangeFailed);
```