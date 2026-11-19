```
int isupper (int c)
uppercase letter
```

```
int isxdigit (int c)
hexadecimal digit
```

```
int tolower (int c)
Convert c to lowercase
```

```
int toupper (int c)
Convert c to uppercase
```

# <stdio>

```
FILE *fopen (char *filename, char *mode)
Opens the named file and returns a file stream, or NULL if the attempt fails. Legal values for mode include:
"r" open text file for reading.
"w" open text file for writing, discard previous contents if any
"a" append; open or create file for writing at end of file
"r+" open text file for update (reading and writing)
"w+" create file for update, discard previous contents if any
"a+" append; open or create text file for update, writing at end
Add "b" for binary mode.
```

```
FILE *freopen (char *filename, char *mode, FILE *stream)
Opens the file with the specified mode and associates the stream with it. It returns stream or NULL if error occurs. It is normally associated with stdin, stdout, or stderr.
```

```
int fflush (FILE *stream)
On an output stream file, it causes any buffered unwritten data to be written; on an input stream, the effect is undefined.
```

```
int fclose (FILE *stream)
Flushes any unwritten data from stream, discards any unwritten buffered input and closes the stream. It returns EOF if any errors occurred, and zero otherwise.
```

```
int remove (char *filename)
Removes (deletes) the named file. It returns nonzero if the attempt fails.
```

```
int rename (char *oldname, char *newname)
Changes the name of a file. It returns nonzero if the attempt fails.
```