# Using PropertyData Objects

It might be useful to save configuration information to an Encog EG file. The **PropertyData** object works something like a hash map, in that it can store a series of name-value pairs. You can create these name value pairs in a **PropertyData** object and store it in your EG files. Encog does not use **PropertyData** objects directly; they are simply ways for you to store configuration information that your program might need.

# Using TextData Objects

Text files can also be stored inside of Encog. The **TextData** allows a string to be stored in the Encog EG file. This string can be long. It is often used to attach “readme.txt” type information to an Encog .EG file.

# Other Useful EG File Operations

There are other useful classes and methods that can be used with the Encog persisted collection class. These will be covered in the following sections.

# Memory-Based Encog Collections

The **EncogMemoryCollection** works similarly to a C# Collection object. It allows the entire contents of an Encog EG file to be loaded into memory. Using the regular **EncogPersistedCollection** object, which was just discussed, will allow your application to support very large Encog EG files. However, for short files it may be easier to simply load and save the entire file at once.

The **EncogMemoryCollection** provides **Load** and **Save** methods. The **Load** method will read the entire contents of an Encog EG file into memory. The **Save** method will save the contents of the collection to an Encog EG file on disk.