# Warning: You Cannot Delete the Current Directory

If you forget which directory is current, you can run into a pitfall when using WHERE= clauses. The WHERE= clause does not change the current directory as the system searches through the tree for objects to be selected. In Program 6.28, for example, the current directory remains the univariate#1 directory (denoted by the caret) throughout the operation. Therefore the delete statement is illegal because the system thinks you are trying to delete the univariate#1 directory.

```
Program 6.28: Attempt to Delete the Current Directory
proc document name=work.firstdoc(write)
label="Temporary Copy of MYLIB.FIRSTDOC to demonstrate destructive operations";
copy mylib.firstdoc to ^. ①
run;
dir univariate#1;
delete ^(where=(_path ? '^Age')) /levels=all; ②
run;
quit;
```

+   Demonstrates the techniques on a copy of important data rather than the original. This line brings in a copy of the mylib.firstdoc folders at the root level.

+   Use the pathname component separator, the \ character, if you want to ensure that you are only working with the keyword of AGE. Otherwise, you might delete paths that contain any word that contains the syllable –age, such as storage. That's probably not what you want.

One way to fix Program 6.28 is to set the target directory to something besides the current directory. Program 6.29 illustrates the change that you need to make. The program uses a copy of MYLIB.FIRSTDOC in order to avoid problems. The intent of the original program was to remove all output from the UNIVARIATE procedure that pertained to the variable AGE.

```
Program 6.29: Corrected Version
proc document name=work.firstdoc(write) label="Temporary Copy of MYLIB.FIRSTDOC to demonstrate destructive operations";
copy mylib.firstdoc to ^;
run;
/* current directory is root */
list ^(where=(_path ? '^Age')) /levels=all;
run;
delete univariate(where=(_path ? '^Age')) /levels=all;
run;
list /levels=all;
run;
quit;
```

Output 6.13 shows that the folders pertaining to the AGE variable were indeed deleted.

Output 6.13: Deleting Using a WHERE= Clause