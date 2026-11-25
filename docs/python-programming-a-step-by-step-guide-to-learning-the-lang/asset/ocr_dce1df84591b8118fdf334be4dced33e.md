Here is an example of how to open a file for reading in Python:

```
file_object = open("example.txt", "r")
```

This will open the file “example.txt” in read mode and return a file object, which can be used to read the contents of the file. Once you are finished working with the file, you should close it using the close() method of the file object.

Here is an example of how to read the contents of a file, and then close it:

# Code 9.1: A program to read the content of a file.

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

# 9.1.2 File Modes

File modes in Python are used to specify the type of access a file should have when it is opened. The mode can be specified as a string using the following characters:

Here is a table of the different file modes:

# Table 9.1: Different modes of file

| Mode | Description |
| :--- | :--- |
| 'r' | Open text file for reading. (default) |
| 'w' | Open the file for writing. Creates the file if it does not exist or truncates the file if it exists. |
| 'x' | Open the file for exclusive creation. If the file already exists, raises a FileExistsError. |
| 'a' | Open the file for writing. Creates the file if it does not exist. The pointer is placed at the end of the file. If the file exists, data is appended. |