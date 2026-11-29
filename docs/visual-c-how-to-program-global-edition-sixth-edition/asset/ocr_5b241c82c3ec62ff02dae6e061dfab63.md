c) User gives invalid input

![](bbox=[0.185, 0.145, 0.41, 0.235])

d) Error message is displayed

![](bbox=[0.515, 0.145, 0.675, 0.235])

Fig. 17.13 | Using classes File and Directory. (Part 4 of 4).

Line 28 uses File method Exists to determine whether the user-specified text is the name of an existing file. If so, line 31 invokes private method GetInformation (lines 80–101), which calls File methods GetCreationTime (line 89), GetLastWriteTime (line 94) and GetLastAccessTime (line 99) to access file information. When method GetInformation returns, line 37 instantiates a StreamReader for reading text from the file. The StreamReader constructor takes as an argument a string containing the name and path of the file to open. Line 39 calls StreamReader method ReadToEnd to read the entire contents of the file as a string, then appends the string to outputTextBox. Once the file has been read, the using block disposes of the corresponding object, which closes the file.

If line 28 determines that the user-specified text is not a file, line 50 determines whether it’s a directory using Directory method Exists. If the user specified an existing directory, line 54 invokes method GetInformation to access the directory information. Lines 57–58 call Directory method GetDirectories to obtain a string array containing the names of the subdirectories in the specified directory. Lines 63–66 display each element in the string array. Note that, if line 50 determines that the user-specified text is not a directory name, lines 71–73 notify the user that the name the user entered does not exist as a file or directory.

# 17.9.2 Searching Directories with LINQ

We now consider another example that uses file- and directory-manipulation capabilities. Class LINQToFileDirectoryForm (Fig. 17.14) uses LINQ with classes File, Path and Directory to report the number of files of each file type that exist in the specified directory path. The program also serves as a “clean-up” utility—when it finds a file that has the .bak filename extension (i.e., a backup file), the program displays a MessageBox asking the user whether that file should be removed, then responds appropriately to the user’s input. This example also uses LINQ to Objects to help delete the backup files.

When the user clicks Search Directory, the program invokes searchButton_Click (lines 23–62), which searches recursively through the directory path specified by the user. If the user inputs text in the TextBox, line 27 calls Directory method Exists to determine whether that text is a valid directory. If it’s not, lines 30–31 notify the user of the error.