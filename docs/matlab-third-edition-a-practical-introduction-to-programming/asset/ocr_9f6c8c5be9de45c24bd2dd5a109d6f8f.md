beginning. In other words, appending to a file means adding to what was already there.

There are many different file types, which use different filename extensions. For now, we will keep it simple and just work with .dat or .txt files when working with data, or text, files. There are several methods for reading from files and writing to files; we will, for now, use the load function to read and the save function to write to files. More file types and functions for manipulating them will be discussed in Chapter 9.

# 3.6.1 Writing Data to a File

The save command can be used to write data from a matrix to a data file, or to append to a data file. The format is:

```
save filename matrixvariablename -ascii
```

The "-ascii" qualifier is used when creating a text or data file. For example, the following creates a matrix and then saves the values from the matrix variable to a data file called "testfile.dat":

```
>> mymat = rand(2,3)
mymat =
   0.4565    0.8214    0.6154
   0.0185    0.4447    0.7919
>> save testfile.dat mymat -ascii
```

This creates a file called "testfile.dat" that stores the numbers:

```
   0.4565    0.8214    0.6154
   0.0185    0.4447    0.7919
```

The type command can be used to display the contents of the file; note that scientific notation is used:

```
>> type testfile.dat
4.5646767e-001   8.2140716e-001   6.154335e-001
1.8503643e-002   4.4470336e-001   7.9193704e-001
```

Note that if the file already exists, the save command will overwrite the file; save always writes from the beginning of a file.

# 3.6.2 Appending Data to a Data File

Once a text file exists, data can be appended to it. The format is the same as the preceding, with the addition of the qualifier "-append". For example, the