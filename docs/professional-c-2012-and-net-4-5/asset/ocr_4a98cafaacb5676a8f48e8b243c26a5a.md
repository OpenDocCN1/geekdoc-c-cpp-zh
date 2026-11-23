> NOTE C# offers a the using statement where the compiler itself creates a try/finally block calling the Dispose method in the finally block. The using statement is available on objects implementing a Dispose method. You can read the details of the using statement in Chapter 14.

# Throwing the User-Defined Exceptions

Now take a look at the definition of the class that handles the file reading and (potentially) throws your user-defined exceptions: ColdCallFileReader. Because this class maintains an external file connection, you need to ensure that it is disposed of correctly in accordance with the principles outlined for the disposing of objects in Chapter 4, “Inheritance.” Therefore, you derive this class from IDisposable.

First, you declare some private fields (code file ColdCallFileReader/ColdCallFileReader.cs):

```
public class ColdCallFileReader : IDisposable
{
    private FileStream fs;
    private StreamReader ar;
    private uint nPeopleRing;
    private bool isDisposed = false;
}
```

FileStream and StreamReader, both in the System.IO namespace, are the base classes that you will use to read the file. FileStream enables you to connect to the file in the first place, whereas StreamReader is designed to read text files and implements a method, ReadLine, which reads a line of text from a file. You look at StreamReader more closely in Chapter 24, “Manipulating Files and the Registry,” which discusses file handling in depth.

The isDisposed field indicates whether the Dispose method has been called. ColdCallFileReader is implemented so that after Dispose has been called, it is not permitted to reopen connections and reuse the object. isOpen is also used for error checking — in this case, checking whether the StreamReader actually connects to an open file.

The process of opening the file and reading in that first line — the one that tells you how many people are in the file — is handled by the Open method:

```
public void Open(string fileName)
{
    if (isDisposed)
        throw new ObjectDisposedException("PeopleToRing");

    fs = new FileStream(fileName, FileMode.Open);
    ar = new StreamReader(fs);

    try
    {
        string firstLine = ar.ReadLine();
        nPeopleRing = uint.Parse(firstLine);
        isOpen = true;
    }
    catch (FormatException ex)
    {
        throw new ColdCallFileFormatException(
            "First line isn't an integer", ex);
    }
}
```