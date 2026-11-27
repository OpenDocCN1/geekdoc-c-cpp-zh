# Table 3-14 File Stream Data Types

| File Stream Data Type | Description |
| :--- | :--- |
| ofstream | Output file stream. This data type can be used to open output files and write data to them. If the file does not exist, the open operation will create a new file. If the file already exists, its contents will be discarded unless the ios::app flag is set. This data type can be used to create a new file, empty the file of the same name in its place. With the ofstream data type, data may only be output to the file; data cannot be read from the file, but not vice versa. |
| ifstream | Input file stream. This data type can be used to open input files and read data from them. If the file does not exist, the open operation will fail. With the ifstream data type, data may only be read from the file; data cannot be written to the file, but not vice versa. |
| fstream | General file stream. This data type can be used to open files for both input and output. This data type can be used to open input files, write data to them, and read data from them. With the fstream data type, data may be output from variables to a file, or data from a file into variables. |

![](bbox=[0.04, 0.4, 0.1, 0.45])

> NOTE: In this section we only discuss the ofstream and ifstream types. The fstream type is covered in Chapter 11.

Here are example statements that define ofstream and ifstream objects:

```
ofstream outputFile;
ifstream inputFile;
```

These two file stream objects, outputFile and inputFile, could have been named using any legal C++ identifier names. However, as is good programming practice, they were given descriptive names that indicate their purpose. The data type of each object is ofstream type, so data can be written to any file associated with it. The inputFile object is of the ifstream type, so data can be read from any file it is associated with.

Step 3: Open the file.

Before data can be written to or read from a file,