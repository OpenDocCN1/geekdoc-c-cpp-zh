```
public:
    explicit FileError(string filename) : m_filename { move(filename) } {}
    const char* what() const noexcept override { return m_message.c_str(); }
    virtual const string& getFilename() const noexcept { return m_filename; }
protected:
    virtual void setMessage(string message) { m_message = move(message); }
private:
    string m_filename;
    string m_message;
};
```

As a good programming citizen, you make `FileError` a part of the standard exception hierarchy. It seems appropriate to integrate it as a child of `exception`. When you derive from `exception`, you can override the `what()` member function, which is the prototype shown and which must return a `const char*` string that is valid until the object is destroyed. In the case of `FileError`, this string comes from the `m_message` data member. Derived classes of `FileError` can set the message using the protected `setMessage()` member function. The generic `FileError` class also contains a filename and a public accessor for that filename.

The first exceptional situation in `readIntegerFile()` occurs when the file cannot be opened. Thus, you might want to write a `FileOpenError` exception derived from `FileError`:

```
class FileOpenError : public FileError
{
    public:
        explicit FileOpenError(string filename) : FileError { move(filename) }
        {
            setMessage(format("Unable to open ().", getFilename()));
        }
};
```

The `FileOpenError` exception calls `setMessage()` to change the `m_message` string to represent the file-opening error. Note that in the body of the constructor, `getFilename()` is used to get the filename. The filename parameter cannot be used for this as the ctor-initializer has moved `filename` in the call to the `FileError` constructor. As you know, after a move operation, you shouldn't use an object any longer.

The second exceptional situation in `readIntegerFile()` occurs if the file cannot be read properly. It might be useful for this exception to include the line number where the error occurred, as well as the filename in the error message string returned `what()`. Here is a `FileReadError` exception derived from `FileError`:

```
class FileReadError : public FileError
{
    public:
        explicit FileReadError(string filename, size_t lineNumber)
            : FileError { move(filename) }, m_lineNumber { lineNumber }
        {
            setMessage(format("Error reading (), line {}",
                getFilename(), lineNumber));
        }

    virtual size_t getLineNumber() const noexcept { return m_lineNumber; }
```