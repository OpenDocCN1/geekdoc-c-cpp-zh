As a good programming citizen, you should make FileError a part of the standard exception hierarchy. It seems appropriate to integrate it as a child of runtime_error. When you write a subclass of runtime_error (or any other exception in the standard hierarchy), you need to override the what() method, which has the prototype shown and is supposed to return a const char* string that is valid until the object is destroyed. In the case of FileError, this string comes from the mMsg data member, which is set to * in the constructor. Subclasses of FileError must set this mMsg string to something different if they want a different message.

The generic FileError class also contains a filename and an accessor for that filename.

The first exceptional situation in readIntegerFile() occurs if the file cannot be opened. Thus, you might want to write a FileOpenError subclass of FileError:

```
```cpp
class FileOpenError : public FileError
{
    public:
    FileOpenError(const string& fileNameIn);
};
FileOpenError::FileOpenError(const string& fileNameIn) : FileError(fileNameIn)
{
    mMsg = "Unable to open * + fileNameIn;
}
```
Code snippet from ExceptionsAndPolymorphism/WritingExceptions.cpp
```

![](bbox=[0.04, 0.32, 0.08, 0.38])

The FileOpenError changes the mMsg string to represent the file-opening error.

The second exceptional situation in readIntegerFile() occurs if the file cannot be read properly. It might be useful for this exception to contain the line number of the error in the file, as well as the filename and the error message string returned from what(). Here is a FileReadError subclass of FileError:

```
```cpp
class FileReadError : public FileError
{
    public:
    FileReadError(const string& fileNameIn, int lineNumIn);
    int getLineNum() { return mLineNum; }
    protected:
    int mLineNum;
};
FileReadError::FileReadError(const string& fileNameIn, int lineNumIn)
: FileError(fileNameIn), mLineNum(lineNumIn)
{
    ostringstream ostr;
    ostr << "Error reading * << fileNameIn << " at line " << lineNumIn;
    mMsg = ostr.str();
}
```
Code snippet from ExceptionsAndPolymorphism/WritingExceptions.cpp
```

![](bbox=[0.04, 0.62, 0.08, 0.68])