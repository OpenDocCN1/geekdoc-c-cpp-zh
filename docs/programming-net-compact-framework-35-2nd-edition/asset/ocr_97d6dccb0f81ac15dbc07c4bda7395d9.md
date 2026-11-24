Tables A.3 through A.14 list our recommendations for Hungarian prefixes for various .NET Compact Framework types. Because .NET Compact Framework namespaces, classes, and other types have the same names as their .NET Framework counterparts, this set of Hungarian prefixes can also work for .NET Framework projects.

# TABLE A.3: Hungarian Prefixes for Usage and System Classes

| Class or Usage Type | Prefix | Examples |
|---|---|---|
| Integer used as a count of bytes | cb | cbReturnBuffer, cbLength |
| Integer used as a count of characters | cch | cchMaxName, cchSearchBuffer |
| Integer used as an index for a loop | i | iItem, iFont, iFile |
| Array of any type | a (used prior to type-specific type) | int [] ai = new int[10]; // Array of integers ai[0] = 1; ai[1] = 2; string [] astrName; // Array of strings char [] achPassword; // Array of characters Button [] acmdWizard; // Array of buttons Control [] actrlSearch; // Array of controls |
| Delegate | dele | deleFileFound, deleAddItem |
| EventArgs | e | e (the standard event argument for all event handlers) |
| Exception | ex | ex (the standard exception argument for all exception types) |
| Object | obj | objDebugInput, objItem, objCollectionStart |
| String | str | strPath, strFileName, str |