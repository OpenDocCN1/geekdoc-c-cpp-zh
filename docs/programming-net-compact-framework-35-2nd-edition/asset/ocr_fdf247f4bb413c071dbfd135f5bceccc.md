# TABLE 9.1: Available RAPI Functions (Continued)

| RAPI Function | Description |
|---|---|
| CeCreateDatabase | Creates a new property database (obsolete—use CeCreateDatabaseEx instead) |
| CeCreateDatabaseEx | Creates a new property database with an associated GUID |
| CeDeleteDatabase | Deletes a database by object ID value |
| CeDeleteDatabaseEx | Deletes a database by object ID and GUID |
| CeDeleteRecord | Deletes a database record |
| CeEnumDBVolumes | Enumerates all mounted property database volumes |
| CeFindAllDatabases | Returns a subset of the data returned by the general-purpose database enumeration functions. The reduction in requested data causes this to run faster than the general-purpose enumeration functions |
| CeFindFirstDatabase | Starts enumerating all property databases in the object store |
| CeFindFirstDatabaseEx | Starts enumerating all property databases in the system or on the indicated database volume |
| CeFindNextDatabase | Continues enumeration started with CeFindFirstDatabase |
| CeFindNextDatabaseEx | Continues enumeration started with CeFindFirstDatabaseEx |
| CeFlushDBVol | Forces a save of database changes from program memory to storage |
| CeMountDBVol | Issues a mount request for a database volume |
| CeOpenDatabase | Opens a database (obsolete—use CeOpenDatabaseEx instead) |
| CeOpenDatabaseEx | Opens a database by name or by GUID |
| CeReadRecordProps | Reads a database record |
| CeReadRecordPropsEx | Reads a database record, optionally allocating memory from a provided Win32 heap |
| CeSeekDatabase | Sets the current database record based on selection criteria |