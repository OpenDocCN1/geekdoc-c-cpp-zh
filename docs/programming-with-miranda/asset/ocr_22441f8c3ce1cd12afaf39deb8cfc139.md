```
compresscopy :: [char] -> [char] -> [sys_message]
compresscopy infile outfile
  = [Tofile outfile (xcompress (read infile))]
  where
    xcompress = filter ( ) . isspace)
    isspace x = (x = ' ') \/ (x = '\t') \/ (x = '\n')
```

# Appending to files

Sometimes, it is necessary to add to an existing file rather than write a new file. This can be achieved using the constructor Appendfile, which takes a string representing the name of a file that will have data concatenated to it. This element must appear in the sys_message before any Tofile element that writes to file.

```
add_to_diary :: [char] -> [sys_message]
add_to_diary message
  = [Appendfile "diary", Tofile "diary" message]
```

# 8.4.3 Formatted output

Data values other than character lists, can be written to output files using show. For example:

```
writeint :: [char] -> num -> [sys_message]
writeint outfile n = [Tofile outfile (show n)]
```

Two restrictions apply:

+   1. Infinite data values cannot be written to a file.
+   2. The show keyword only works for known types. It will not work for functions, and abstract types require the special treatment described in Chapter 7.

If show did not exist then it would be necessary to write separate functions to convert values to character lists; thus the above example could be written as:

```
writeint :: [char] -> num -> [sys_message]
writeint outfile n
  = [Tofile outfile (int_to_string n)]
  || using int_to_string as shown in Chapter 2
```