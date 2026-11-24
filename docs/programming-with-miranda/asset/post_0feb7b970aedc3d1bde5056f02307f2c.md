
function, which is of type [char] -> [char]. The parameter to read is a string (that is, a list of characters) representing a UNIX file.2 The return value is a string containing the contents of the file; if the file does not exist or cannot be read, Miranda halts its evaluation and gives an error message.

The example below shows how the grep program, developed throughout this book, can be adapted to work for file input. It uses the built-in function read together with the predefined function lines which splits a flat string into a list of strings using the newline as a delimiter:

```
in_grep :: [char] -> [char] -> [[char]]
in_grep regexp filename
  = grep regexp (lines . read) filename
```

Another demonstration of the use of read is the following wordcount program. This is similar to the standard UNIX facility wc, which counts the total number of characters, words and lines in a given file.

In this program, the expression read infile evaluates (lazily) to a string (a list of char) representing the entire content of the specified input file; this list is used as the input to the auxiliary function xwc, which is initialized with zero values in the three accumulators representing the number of lines, words and characters in the input file. Notice that xwc does not need to check for any special “end-of-file” marker—the end of the data is represented by the empty list.

```
wordcount :: [char] -> (num, num, num)
wordcount infile
  = xwc (read infile) 0 0 0
  where
    xwc [] nlines nwords nchars
      = (nlines, nwords, nchars)
    xwc (first : second : rest) nlines nwords nchars
      = xwc rest nlines (nwords + 1) (nchars + 2),
        if member [' ','\t'] second
      = xwc rest (nlines + 1) (nwords + 1) (nchars + 2),
        if second = '\n'
      = xwc rest nlines nwords (nchars + 1),
        otherwise
    xwc (first : rest) nlines nwords nchars
      = xwc rest nlines nwords (nchars + 1),
        if member [' ','\t'] first
      = xwc rest (nlines + 1) nwords (nchars + 1),
        if first = '\n'
      = (nlines, nwords + 1, nchars + 1),
        otherwise
```

The characters in the file are read lazily (a character at a time) and are discarded as soon as they have been scanned (this is evident from the fact that none of the alternative return values for `xwc` contain the name `first`).³

## 8.2.2 Formatted input—readvals

The built-in function `read` only returns a list of characters, yet programs often require values of other types. To this end, Miranda provides the `readvals` function, which takes a string representing a file and returns a list of values of a specified type (and so the type of `readvals` is `[char] -> [*]`). Each value in the input file must appear on a separate line and will be returned as a separate item in the list; blank lines and Miranda `||` comments may be embedded in the input file and are *not* read into the resultant list.

UNIX represents the user's screen and keyboard as a file,⁴ so that it is possible to read from the keyboard in the same manner as reading from a file (similarly, it is possible to write to a file and have the data appear on the screen). In recognition of this fact, Miranda's `readvals` function checks with the operating system to determine whether the input is actually coming from a file or is coming from a keyboard; if the input comes from a keyboard, `readvals` checks for errors and reacts to bad data by prompting the user to repeat the line (the bad values are omitted from the result list). If the input file is not connected to a keyboard, bad data will cause the program to terminate with an error message.

The following example shows how an input file could be treated as a list of numbers:

```
numberlist :: [num]
numberlist = readvals "data"
```

Note that Miranda must be able to determine the type of input file used by `readvals`. Thus, despite the polymorphic type of `readvals`, the programmer must specify a monomorphic (non-polymorphic) type each time it is used. To omit the type leads to a compile-time error:

```
numberlist = readvals "data"
```

```
compiling script.m
checking types in script.m
type error - readvals or $+ used at polymorphic type :: [*]
(Line 1 of "script.m")
```

³In principle, the program should be able to deal with any size of file; unfortunately, with the current implementation, Miranda runs out of space for very large input files.
⁴For example, the file `/dev/tty` represents the screen and keyboard currently being operated by the user.

## Exercise 8.1

Adapt the wordcount program so that it will work for more than one input file.

## Exercise 8.2

Explain why the following code is incorrect:

```
wrongsplit infile
  = first second
  where first = hd inlist
        second = tl inlist
        inlist = readvals infile
```

## User-defined formatting

The readvals function operates on the whole file at once and expects all items in the file to be the same type. However, the data file might contain items of different type, in which case it is necessary to treat the file as a list of characters and then to define a collection of functions which will translate a part of the file into data of a different type. The following examples illustrate how to translate data from a list of characters to whatever type is required by the rest of the program. Each user-defined formatting function translates a small portion of data from the start of the file. For each function there is also a data-discarding mirror, which is required in order to access the remainder of the file's data. These functions operate in pairs, much like hd and tl or takewhile and dropwhile.

read first integer from input file

```
readint :: [char] -> num
readint infile
  = string_to_int (takewhile digit (read infile))
    || where
    || string_to_int was defined in Chapter 2
```

drop first integer from input file

```
dropint :: [char] -> [char]
dropint infile
  = (dropwhile notdigit (dropwhile digit (read infile)))
```

read first word from input file

```
readword :: [char] -> [char]
readword infile
  = (takewhile notspace (read infile))
```

drop first word from input file

```
dropword :: [char] -> [char]
dropword infile
  = (dropwhile isspace (dropwhile notspace (read infile)))
```

general-purpose character handlers:

```
isspace x = member [' ', '\t', '\n'] x
notspace = (~) . isspace
notdigit = (~) . digit
```

digit is built-in: digit x = '0' <= x <= '9'

readN will read up to a specified number of characters from its given input file, and result in a tuple containing a count of the number of characters actually read together with those characters

```
readN :: [char] -> ([char],num)
readN infile nchars
  = (instringLength, instring),
    if instringLength < nchars
  = (nchars, take nchars instring),
    otherwise
  where
    instringLength = # instring
    instring = read infile
```

```
dropN :: [char] -> ([char],num)
dropN infile nchars
  = (instringLength, []),
    if instringLength < nchars
  = (nchars, drop nchars instring), otherwise
  where
    instringLength = # instring
    instring = read infile
```

## Exercise 8.3

Provide the functions `readbool` and `dropbool` which, respectively, will read and discard a Boolean value from the start of an input file.

## 8.2.3 Safe input—filemode

So far, the discussion of file input has assumed that the desired input file exists and that the user is entitled to access it. This is clearly not a safe assumption in anything other than a development context. It is possible to check the status of a given file using the built-in `filemode` function, which is of type `[char] -> [char]`. The parameter represents a file and the return value represents its UNIX user access permissions.

If the result string is empty then the file does not exist. Otherwise it will contain four characters:

- The first position will be the character `'d'` if the file is a directory or `'-'` if it is not.
- The second position will be the character `'r'` if the file is readable or `'-'` if it is not readable.
- The third position will be the character `'w'` if the file is writable or `'-'` if it is not writable.
- The final position will be the character `'x'` if the file is executable or `'-'` if it is not executable.

Making use of this information, the `wordcount` program can now be made safe by checking the file status before applying `xwc`:

```
wordcount :: [char] -> (num, num, num)
wordcount infile
  = error "can't open" ++ infile,
    if cantopen (filemode infile)
  = xwc (read infile) 0 0 0,
    otherwise
  where
    cantopen [] = True
    cantopen ('d' : rest) = True
    cantopen (any : '-': rest) = True
    cantopen anyother = False
```
