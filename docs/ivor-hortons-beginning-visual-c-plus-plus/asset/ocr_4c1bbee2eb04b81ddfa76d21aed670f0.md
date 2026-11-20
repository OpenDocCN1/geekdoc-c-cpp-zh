+   3. Add a public function with a return type of `void` and a single parameter of type `StreamingContext` to deal with the non-serializable fields when an object is serialized, and mark the function with the `OnSerializing` attribute.

+   4. Add a public function with a return type of `void` and a single parameter of type `StreamingContext` to deal with the non-serializable fields when an object is deserialized, and mark the function with the `OnDeserialized` attribute.

+   5. Add a using declaration for the `System::Runtime::Serialization` namespace to the header file containing the class.

# Serializing an Object

Serializing an object means writing it to a stream, so you first must define the stream that is the destination for the data defining the object. A stream is represented by a `System::IO::Stream` class, which is an abstract ref class type. A stream can be any source or destination for data that is a sequence of bytes; a file, a TCP/IP socket, and a pipe that allows data to be passed between two processes are all examples of streams.

You will usually want to serialize your objects to a file, and the `System::IO::File` class contains static functions for creating objects that encapsulate files. You use the `File::Open()` function to create a new file or open an existing file for reading and/or writing. The `Open()` function returns a reference of type `FileStream*` to an object that encapsulates the file. Because `FileStream` is a type that is derived from `Stream`, you can store the reference that the `Open()` function returns in a variable of type `Stream^`. The `Open()` function comes in three overloaded versions, and the version you will be using has the following form:

```
FileStream^ Open(String^ path, FileMode mode)
```

The `path` parameter is the path to the file that you want to open and can be a full path to the file, or just the file name. If you just specify an argument that is just a file name, the file will be assumed to be in the current directory.

The `mode` parameter controls whether the file is created if it does not exist, and whether the data can be overwritten if the file does exist. The `mode` argument can be any of the `FileMode` enumeration values described in the following table.

| FILEMODE ENUMERATOR | DESCRIPTION |
| :--- | :--- |
| CreateNew | Requests that a new file specified by `path` be created. If the file already exists, an exception of type `System::IO::IOException` is thrown. You use this when you are writing a new file. |
| Truncate | Requests that an existing file specified by `path` be opened and its contents discarded by truncating the size of the file to zero bytes. You use this when you are writing an existing file. |
| Create | Specifies that if the file specified by `path` does not exist, it should be created, and if the file does exist, it should be overwritten. You use this when you are writing a file. |