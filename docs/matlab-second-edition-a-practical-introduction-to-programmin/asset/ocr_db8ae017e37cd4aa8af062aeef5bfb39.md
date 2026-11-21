![](bbox=[0.11, 0.12, 0.56, 0.42])

FIGURE 2.4 Plot of sin and cos in one Figure Window with a legend

we will demonstrate which are the simplest methods used to read from an external data file and also to write to an external data file.

There are basically three different operations, or *modes*, on files. Files can be:

+   - read from
+   - written to
+   - appended to

Writing to a file means writing to a file, from the beginning. Appending to a file is also writing, but starting at the end of the file rather than the beginning. In other words, appending to a file means adding to what was already there.

There are many different file types, which use different filename extensions. For now, we will keep it simple and just work with *.dat or *.txt files when working with data, or text, files. There are several methods for reading from files and writing to files; we will for now use the load function to read and the save function to write to files. More file types and functions for manipulating them will be discussed in Chapter 9.

**Note**
If the file already exists, the **save** function will overwrite the file. Remember that **save** always begins writing from the beginning of a file.

# 2.6.1 Writing data to a file

The save function can be used to write data from a matrix to a data file, or to append to a data file. The format is:

```
save filename matrixvariablename -ascii
```

The "-ascii" qualifier is used when creating a text or a data file. Use the following to create a matrix and then saved the values of the matrix variable to a data file called testfile.dat:

```
>> mymat = rand(2,3)
mymat =
   0.4565   0.8214   0.6154
   0.0185   0.4447   0.7919

>> save testfile.dat mymat -ascii
```

This creates a file called testfile.dat that stores the numbers:

```
0.4565   0.8214   0.6154
0.0185   0.4447   0.7919
```