3. Which of the following programs correctly sets the appropriate system options and calls the macro `Prtlst`? Assume that `Prtlst` is stored in an autocall library as a text file and that it has not been compiled during the current SAS session.

```
a. libname mylib 'c:\mylib';
filename macrosr 'mylib.macscr';
options mautosource sasautos=(macsr, sasautos);
%prtlst
```

```
b. libname mylib 'c:\mylib';
filename macrocatalog 'mylib.macscr';
%prtlst
```

```
c. filename mylib 'c:\mylib';
options mautosource sasautos=(sasautos,mylib);
%prtlst
```

```
d. libname mylib 'c:\mylib';
options mautosource sasautos=mylib;
%prtlst
```

Correct answer: c

To call a macro that is stored in an autocall library, you must specify both the MAUTOSOURCE system options and the SASAUTOS= system option. The SASAUTOS= system option can be set to include multiple pathnames or filerefs. Once these two system options are set, you can call the macro by preceding the macro name with a percent sign.

4. If you use the Stored Compiled Macro Facility,

+   a. the macro processor does not compile a macro every time it is used.

+   b. the only compiled macros that the Stored Compiled Macro Facility can access are those that are stored in the `Sasmacr` catalog.

+   c. you need to specify the MSTORED and SASMSTORE= system options.

+   d. all of the above

Correct answer: d

The Stored Compiled Macro Facility enables you to store compiled macros permanently so that you can reuse them in later SAS sessions without compiling them again. Compiled macros must be stored in a catalog named `Sasmacr`, and both the MSTORED system option and the SASMSTORE= system option must be specified.

5. Which of the following correctly creates a permanently stored compiled macro?

```
a. libname macrolib 'c:\mylib';
options sasstore;
%macro prtlst; / store
proc print data=&syslast (obs=5);
title "Listing of &syslast data set*";
run;
%mend;
```

```
b. libname macrolib 'c:\mylib';
options stored sasstore=macrolib;
%macro prtlst / store;
proc print data=&syslast (obs=5);
```