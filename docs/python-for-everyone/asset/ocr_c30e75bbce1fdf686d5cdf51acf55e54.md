+   * s.strip()

+   * s.strip(chars)

This method returns a new version of string s in which white space (blanks, tabs, and newlines) is removed from both ends (front and back) of s. If an argument is provided, characters in the string chars are removed instead of white space.

**Parameter:** chars A string specifying the characters to remove

**Returns:** A new version of the string

+   * s.upper()

This method returns a new string that is the uppercase version of string s.

**Returns:** A new uppercase version of the string

# # File Input/Output

# ## Common Methods and Functions

The following methods and functions are common to both text and binary files.

+   * open(filename, mode)

This function opens a text or binary file named filename and associates it with a file object. A file can be opened for reading, writing, or both reading and writing. When a file is opened for reading, the file must exist or an exception is raised. When a file is opened for writing, the file does not exist, a new file is created; otherwise the contents of the existing file are erased. When a file is opened in append mode and the file does not exist, a new file is created; otherwise new text is appended to the end of the existing file.

**Parameters:** filename A string indicating the name of the file on disk mode A string indicating the mode in which the file is opened Modes for a text file are: read ("r"), write ("w"), append ("a"), and read/write ("r+"). Modes for a binary file are: read ("rb"), write ("wb"), append ("ab"), and read/write ("rb+").

**Returns:** A file object that is associated with the file on disk

+   * f.close()

This method closes an open file. It has no effect if the file is already closed.

+   * f.seek(offset, relative)

This method moves the file marker to the given byte offset. The relative argument indicates whether the file marker is to be moved relative to the beginning of the file (SEEK_SET), the current position of the file marker (SEEK_CUR), or the end of the file (SEEK_END).

**Parameters:** offset An integer indicating the number of bytes to move the file marker relative One of the constants SEEK_SET, SEEK_CUR, or SEEK_END (defined in the os module)

**Returns:** The new absolute position of the file marker