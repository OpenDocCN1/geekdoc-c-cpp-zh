
Here is an example of how to open a file for reading in Python:

```
file_object = open("example.txt", "r")
```

This will open the file "example.txt" in read mode and return a file object, which can be used to read the contents of the file. Once you are finished working with the file, you should close it using the close() method of the file object.

Here is an example of how to read the contents of a file, and then close it:

### Code 9.1: A program to read the content of a file.

```
file_object = open("example.txt", "r")
print(file_object.read())
file_object.close()
```

You can also use context manager to open a file and this will automatically close the file when the block of code is exited.

```
with open("example.txt", "r") as file_object:
    print(file_object.read())
```

It is important to note that the file you are trying to open should exist in the directory from where the python script is running otherwise it will raise FileNotFoundError.

### 9.1.2 File Modes

File modes in Python are used to specify the type of access a file should have when it is opened. The mode can be specified as a string using the following characters:

### Table 9.1: Different modes of file

| Mode | Description |
| :--- | :--- |
| 'r' | Open text file for reading. (default) |
| 'w' | Open the file for writing. Creates the file if it does not exist or truncates the file if it exists. |
| 'x' | Open the file for exclusive creation. If the file already exists, raises a FileExistsError. |
| 'a' | Open the file for writing. Creates the file if it does not exist. The pointer is placed at the end of the file. If the file exists, data is appended. |
| 'b' | Binary mode |
| 't' | Text mode (default) |

You can also use these modes in combination, for example 'rb' for reading a binary file or 'w+' for both reading and writing.

### 9.1.3 File object Attributes

File objects in Python have several attributes that provide information about the file or allow you to change the file's settings. Here are some common attributes:

- name: The name of the file that the file object is associated with.
- mode: The mode in which the file was opened, as a string (e.g. 'r', 'w', 'a').
- closed: A Boolean indicating whether the file is closed.
- encoding: The name of the encoding used for the file, if it was opened in text mode.
- newlines: The newline mode used for the file, if it was opened in text mode.

Here is an example of how to use some of these attributes:

```
f = open("example.txt", "r")
print(f.name)
f.close()
```

This will print the name of the file, "example.txt"

### 9.1.4 File Encoding

File encoding in Python refers to the way in which characters are represented in a file. The most common file encodings used in Python are UTF-8 and UTF-16. UTF-8 is a variable-width encoding that can represent all Unicode characters, while UTF-16 uses a fixed-width encoding and requires 2 bytes per character. When opening a file in Python, you can specify the encoding using the encoding parameter of the open() function. For example, to open a file named "example.txt" using UTF-8 encoding, you would use the following code:

```
with open("example.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

If you don't specify the encoding when opening a file, Python will try to detect the encoding automatically using a library called chardet. However, this method may not always be reliable, so it's a good practice to specify the encoding explicitly.

You can also use the io module to open a file with a specific encoding.

```
import io
with io.open("example.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

It is important to note that if you are working with non-English text, you should always specify the encoding of the file to ensure that the text is displayed correctly.

### 9.1.5 Closing a File

In Python, a file must be closed after it is no longer needed to free up system resources and to ensure that any changes made to the file are properly saved. There are two ways to close a file in Python: using the close() method and using the with statement. The close() method is used to close a file that was opened using the open() function. For example, the following code opens a file named "example.txt" for reading, reads its contents, and then closes the file:

```
f = open("example.txt", "r")
content = f.read()
f.close()
```

It's important to note that if you forget to close a file, or if an error occurs while the file is open, the file may be left in an inconsistent state and your data may be lost. A more recommended way of opening and closing files is using the with statement. The with statement automatically takes care of closing the file, even if an error occurs. Here's an example:

```
with open("example.txt", "r") as f:
    content = f.read()
```

The file will be closed automatically when the block of code indented under the with statement is finished executing. It is worth noting that the file object returned by the open() function also has a __exit__() method which is called when the block of code indented under the with statement is finished executing, the __exit__() method will then call the close() method.

## 9.2 write() and read() Methods

In Python, the write() and read() methods are used to read and write data to and from files.

The write() method is used to write data to a file. It takes a string as an argument and writes it to the file. For example, the following code opens a file named "example.txt" for writing, writes some text to the file, and then closes the file:

### 9.2.1 Writing to a File

In Python, you can write to a file using the write() method of the file object. The write() method takes a string as an argument and writes it to the file.

Here's an example of writing to a new file "example.txt"

```
with open("example.txt", "a") as f:
    f.write("This is an additional line.")
```

You can also write multiple lines to a file by passing a list of strings to the writelines() method. It writes each element of the list as a separate line in the file.

```
lines = ["Line 1", "Line 2", "Line 3"]
with open("example.txt", "w") as f:
    f.writelines(line + "\n" for line in lines)
```

It's worth noting that the write() method writes the data as bytes, not as a string, so if you want to write string data, you need to encode it first using the encode() method.

```
with open("example.txt", "w", encoding="utf-8") as f:
    f.write("Hello, World!")
```

You can also use io module to write file in python

```
import io
with open("example.txt", "w", encoding="utf-8") as f:
    f.write("Hello, World!")
```

### 9.2.2 Reading from a File

In Python, you can read from a file using the read() method of the file object. The read() method reads the entire contents of the file and returns it as a string.

Here's an example of reading the contents of a file "example.txt":

```
with open("example.txt", "r") as f:
    content = f.read()
    print(content)
```

You can also read the file in chunks, rather than reading the entire file at once, by passing an argument to the read() method. The argument is the number of bytes to read each time. For example, the following code reads the first 100 bytes of the file:

```
with open("example.txt", "r") as f:
    content = f.read(100)
    print(content)
```

## 9.3 Python File Methods

In Python, there are several built-in methods that you can use to work with files:

### Table 9.2: Built in File Methods

| Method Name | Description |
|---|---|
| open(file, mode) | This function is used to open a file and returns a file object. The file parameter is the name of the file, and the mode parameter is used to specify the mode in which the file should be opened, such as 'r' for reading, 'w' for writing, and 'a' for appending. |
| file.read([size]) | This method reads at most size bytes from the file. If the size parameter is not specified, it will read the entire file. |
| file.readline() | This method reads a single line from the file. |
| file.readlines() | This method reads all the lines of the file and returns them as a list. |
| file.write(string) | This method writes the contents of the string to the file. |
| file.writelines(list) | This method writes a list of strings to the file. |
| file.seek(offset[, whence]) | This method changes the file position to the given offset. The whence parameter is optional and defaults to 0, which means absolute file positioning. |
| file.tell() | This method returns the current file position. |
| file.close() | This method closes the file. |
