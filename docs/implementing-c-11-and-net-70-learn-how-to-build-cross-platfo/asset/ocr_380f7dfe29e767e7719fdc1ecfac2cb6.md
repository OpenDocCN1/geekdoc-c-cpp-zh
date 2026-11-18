Now, if we run it, we are expected to see the following output:

```
Demonstrating cryptography improvements.
The certificate name is: OsirisScientific Programmer Ltd, OU=TestUnit, CN=CertificateSubject
```

Figure 3.5: Decoded result of using X500DistinguishedNameBuilder

We will now move on to another extremely useful feature of .NET 7—the TAR API.

# New TAR API

TAR is one of the popular file-archiving algorithms. But despite its popularity, .NET did not have any inbuilt functionality to deal with it. But now it does.

To demonstrate what this new functionality consists of, we will add TarApics file to our project, which will then be populated with the following content:

```
using System.Formats.Tar;
using System.IO.Compression;
```

```
namespace CorelibraryImprovements;
```

```
public static class TarApi
{
}
```

Next, we will add the following method to the class. This method demonstrates how you can use the TAR API to take all the files inside a specified folder and save them in a TAR archive at a specified location.

```
public static void CreateTarFile(
string sourceDirectoryName,
string destinationFileName)
{
TarFile.CreateFromDirectory(
sourceDirectoryName: sourceDirectoryName,
destinationFileName: destinationFileName,
includeBaseDirectory: true);
}
```

Next, we will add the following method to demonstrate how to use the API to extract the content of a TAR file into a specified directory: