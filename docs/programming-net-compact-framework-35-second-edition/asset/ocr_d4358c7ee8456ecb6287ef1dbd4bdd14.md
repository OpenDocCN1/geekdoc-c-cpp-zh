Additionally, desktop programmers may find they are more likely to use binary file I/O in the .NET Compact Framework than on the desktop because .NET's binary serialization classes have not been ported to the .NET Compact Framework. Binary file I/O then becomes a mechanism for “rolling your own” serialization of property values to a file.

To keep things simple, in our example we save and restore only our font settings (Name, Size, and Style). Later in this chapter, we modify the application to use the registry instead of a file for program settings.

Several settings, such as Font.Style, are customized integers. That is, although their definition is derived from Integer, they are not truly a value data type. Some have the FlagsAttribute attribute set. Because the BinaryReader and BinaryWriter classes are designed to work with value data types, you must cast these derived integers to an integer, and because of the FlagsAttribute you will need to use an unchecked cast to do it.

# 5.2.8 Writing Binary Data

Listing 5.7 shows the code for saving the font settings to a file in binary format.

# LISTING 5.7: Saving Data in Binary Format to a File

```
private void SaveSettingsToFile()
{
    // Create the directory if it does not
    // already exist, and make it the
    // current directory.
    if ( ! Directory.Exists(strDirName) )
    {
        Directory.CreateDirectory(strDirName);
    }
    Directory.SetCurrentDirectory(strDirName);

    // Create the file if it does not
    // already exist.
    if ( ! File.Exists(strFileName) )
    {
        File.Create(strFileName).Close();
    }

    // Create a BinaryWriter (wrapped around a
    // FileStream wrapped around the file)
    // for output using the user-specified
    // encoding.
    BinaryWriter bwtFile =
        new BinaryWriter(
```