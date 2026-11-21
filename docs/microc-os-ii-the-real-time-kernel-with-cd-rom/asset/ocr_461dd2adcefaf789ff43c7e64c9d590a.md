# Listing D.1 Example of TO.TBL (Continued)

```
EX1L,   \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST   (1)
EX2L,   \SOFTWARE\uCOS-II\EX2_x86L\BC45\TEST
EX3L,   \SOFTWARE\uCOS-II\EX3_x86L\BC45\TEST
Ix86L,  \SOFTWARE\uCOS-II\Ix86L\BC45
TO,     \SOFTWARE\TO\SOURCE
uCOS-II,\SOFTWARE\uCOS-II\SOURCE
```

You can add an entry to TO.TBL by typing the path associated with a name on the command line, as follows

```
TO name path
```

TO appends this new entry to the end of TO.TBL, which avoids having to use a text editor to add a new entry. If you type

```
TO EX1L
```

TO changes the directory to \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST [LD.1(1)].

TO.TBL can be as long as needed, but each name must be unique. Note that two names can be associated with the same directory. If you add entries in TO.TBL using a text editor, all entries must be entered in uppercase. When you invoke TO at the DOS prompt, the name you specify is converted to uppercase before the program searches through the table. TO searches TO.TBL linearly from the first entry to the last. For faster response, you might want to place your most frequently used directories at the beginning of the file, although this action might not be necessary with today's fast computers.