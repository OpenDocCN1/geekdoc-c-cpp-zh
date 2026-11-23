The full desktop version of the .NET Framework provides higher-level serialization classes. These classes allow objects to be converted into a flattened, serializable format and then back again into objects. The serialization classes include the following:

+   - BinaryFormatter
+   - SoapFormatter
+   - XmlSerializer

Of these three, the .NET Compact Framework Version 3.5 supports only one: XmlSerializer. We will explore using this class to serialize and deserialize objects in this chapter.

# 5.2.1 The File and Directory Classes

The managed-code File and Directory classes, summarized in Table 5.1, provide access to files and directories. They are not used to do the actual I/O, although they can be used to create the objects that are. For instance, File.AppendText returns a StreamWriter object that can be used to add characters to a file.

| Implementation Class | Description | Available Static Methods |
|---|---|---|
| Directory | Manipulates directories | CreateDirectory
Delete
Exists
Move
GetCreationTime
SetCreationTime
GetCurrentDirectory
SetCurrentDirectory
GetDirectories
GetFiles |