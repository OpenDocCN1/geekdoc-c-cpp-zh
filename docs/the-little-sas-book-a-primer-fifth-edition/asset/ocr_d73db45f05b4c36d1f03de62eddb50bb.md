The log contains this note showing the two-level data set name:

NOTE: The data set PLANTS.MAGNOLIA has 5 observations and 6 variables.

Librefs defined using LIBNAME statements will appear in the Active Libraries window of the SAS Explorer. If you double-click the library icon, all the SAS data sets in the library will be listed in the Contents window for the library.

If you print a directory of files on your computer, you will not see a file named PLANTS.MAGNOLIA. That is because operating environments have their own systems for naming files. When run under Windows or UNIX, this data set will be called magnolia.sas7bdat. Under z/OS, the filename would be the *data-set-name* specified in the LIBNAME statement.

![](bbox=[0.647, 0.236, 0.859, 0.409])

**Reading a permanent SAS data set** To use a permanent SAS data set, you can include a LIBNAME statement in your program and refer to the data set by its two-level name. For instance, if you wanted to go back later and print the permanent data set created in the last example, you could use the following statements:

```
```sas
LIBNAME example 'c:\MySASLib';
PROC PRINT DATA = example.magnolia;
   TITLE 'Magnolias';
RUN;
```
```

This time the libref in the LIBNAME statement is EXAMPLE instead of PLANTS, but it points to the same location as before, the MySASLib directory on the C drive. The libref can change, but the member name, MAGNOLIA, stays the same.

The output looks like this:

# **Magnolias**

| Obs | ScientificName | CommonName | MaximumHeight | AgeBloom | Type | Color |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | M. grandiflora | Southern Magnolia | 80 | 15 | E | white |
| 2 | M. campbellii |  | 80 | 20 | D | rose |
| 3 | M. liliflora | Lily Magnolia | 12 | 4 | D | purple |
| 4 | M. soulangiana | Saucer Magnolia | 25 | 3 | D | pink |
| 5 | M. stellata | Star Magnolia | 10 | 3 | D | white |

14 With batch processing under z/OS, you may use Job Control Language (JCL). The DDname is your libref.