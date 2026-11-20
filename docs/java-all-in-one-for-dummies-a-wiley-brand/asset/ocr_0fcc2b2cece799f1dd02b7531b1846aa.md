If you want, you can remove the All Files filter by calling the method setAcceptAllFileFilterUsed, like this:

```
fc.setAcceptAllFileFilterUsed(false);
```

Then only the file filters that you add to the file chooser appear in the Files of Type drop-down list.

# Using Path Objects

Java 1.7 introduces a new type of object called a Path to address several weaknesses of the File class, which has been part of Java since version 1.0. The most egregious of the File class flaws addressed by Path objects is that most of the operations of the File class don't provide detailed error information when problems occur. The delete method of the File class, for example, returns a boolean value to indicate whether the file was deleted, but if the file could not be deleted, there's no way to find out why. Path objects correct this deficiency by throwing exceptions that contain detailed error information if an operation fails.

Note that Path is not actually a class; instead, it's an interface. That means you can't directly create a Path object by calling a constructor. Instead, you use a method of new class called Paths to create Path objects. The naming is confusing — Path versus Paths, interfaces versus classes — but after working with the Paths class to create Path objects, you get used to the distinction.

Both the Path interface and the Paths class are in the java.nio.file package, so any program that uses them should import java.nio.file.*.

Table 1-4 lists the constructor and methods of the Path class.

| Table 1-4 | Path Methods |
| :--- | :--- |
| Method | Description |
| Path copyTo(Path target) | Copies the file to the specified target file. |
| Path moveTo(Path target) | Moves the file to the target path and deletes the original file. |
| Path createDirectory() | Creates the directory on the hard drive if it doesn't already exist. |
| Path createFile() | Creates the file on the hard drive if it doesn't already exist. |