# ### 9.3.1 Writing Variables to a File

The `save` command can be used to write variables to a MAT-file or to append variables to a MAT-file. By default, the `save` function writes to a MAT-file. It can either save the entire current workspace (all variables that have been created) or a subset of the workspace (including, e.g., just one variable). The `save` function will save the MAT-file in the Current Folder, so it is important to set that correctly first.

To save all workspace variables in a file, the command is:

```
save filename
```

The `.mat` extension is added to the filename automatically. The contents of the file can be displayed using `who` with the `-file` qualifier:

```
who -file filename
```

For example, in the following session in the Command Window, three variables are created; these are then displayed using `who`. Then, the variables are saved to a file named "sess1.mat". The `who` function is then used to display the variables stored in that file.

```
>> mymat = rand(3,5);
>> x = 1:6;
>> y = x.^2;
>> who
Your variables are:
mymat  x  y

>> save sess1

>> who -file sess1
Your variables are:
mymat  x  y
```

To save just one variable to a file, the format is

```
save filename variablename
```

For example, just the matrix variable `mymat` is saved to a file called `sess2`:

```
>> save sess2 mymat
>> who -file sess2
Your variables are:
mymat
```

# ### 9.3.2 Appending Variables to a MAT-file

Appending to a file adds to what has already been saved in a file, and is accomplished using the `--append` option. For example, assuming that the variable `mymat` has already been stored in the file "sess2.mat" as just shown, this would append the variable `x` to the file: