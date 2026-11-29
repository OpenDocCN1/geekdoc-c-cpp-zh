Notice that the libref WORK does not appear in the DATA statement. Because the data set has just a one-level name, SAS assigns the default library, WORK, and uses DISTANCE as the member name within that library. The log contains this note with the complete, two-level name:

```
```
NOTE: The data set WORK.DISTANCE has 1 observations and 2 variables.
```
```

**Permanent SAS data sets** Before you can use a libref, you need to define it. You can define libraries using the New Library window. You can also use the LIBNAME statement (covered in the next section) or you can let SAS define the libref for you using direct referencing (covered in section 2.20).^13

To open the New Library window, select Tools ▶ New Library from the menu bar. The BIKES library, defined in the New Library window shown on the right, points to the 'Ruiz Racing Bicycles' folder under the 'MySASLib' folder, on the C drive (Windows).

![](bbox=[0.435, 0.323, 0.835, 0.486])

![](bbox=[0.2, 0.464, 0.4, 0.614])

Librefs defined using the New Library window will appear in the Active Libraries window of the SAS Explorer as shown in the figure on the left. If you double-click the library icon, all the SAS data sets in the library will be listed in the Contents window for the library.

The following program is the same as the preceding one except that it creates a permanent SAS data set. Notice that a two-level name appears in the DATA statement and DATA= option.

```
```
DATA Bikes.distance;
   Miles = 26.22;
   Kilometers = 1.61 * Miles;
RUN;
PROC PRINT DATA = Bikes.distance;
RUN;
```
```

This time the log contains this note:

```
```
NOTE: The data set BIKES.DISTANCE has 1 observations and 2 variables.
```
```

This is a permanent SAS data set because the libref is not WORK.

13 With batch processing under z/OS, you may also use Job Control Language (JCL). The DDname is your libref.