
uncompress [options] [file.Z]

zcat [file.Z]

## Common Options

| Options | Description |
|---|---|
| -c | Write to standard output and don't create or change any files |
| -f | Force compression of a file, even if it doesn't reduce the size of the file or if the target file (file.Z) already exists. |
| -v | Verbose. Report on the percentage reduction for the file. |
| zcat | Writes to standard output. It is equivalent to “uncompress -c”. |
| compress/uncompress | Compress or uncompress a file. Compressed files are stored with a .Z ending. |
| dd [if=infile] [of=outfile] | Copy a file, converting between ASCII and EBCDIC or swapping byte order, as specified |
| gzip/gunzip | Compress or uncompress a file. Compressed files are stored with a .gz ending |
| od [options] file | Octal dump a binary file, in octal, ASCII, hex, decimal or character mode. |
| tar key [options] [file] | Tape archiver refer to man pages for details on creating, listing, and retrieving from archive files. Tar files can be stored on tape or disk. |
| uudecode [file] | Decode a uuencoded file, recreating the original file |
| uuencode [file] new_name | Encode binary file to 7-bit ASCII, useful when sending via email, to be decoded as new_name at destination |

## SPECIAL TOOLS AND UTILITIES

### REGULAR EXPRESSION

Regular expressions are a system for matching patterns in text data, which are widely used in UNIX systems, and occasionally on personal computers as well. They provide a very powerful, but also rather obtuse, set of tools for finding particular words or combinations of characters in strings.

Regular expressions are used by several different Unix commands, including ed, sed, awk, grep and to a more limited extent, vi.

This chapter would teach you how to use regular expression along with awk, sed.

Here sed stands for stream editor is a stream oriented editor which was created exclusively for executing scripts. Thus all the input you feed into it passes through and goes to STDOUT and it does not change the input file.

### INVOKING SED

Before we start, let us make sure you have a local copy of /etc/passwd text file to work with sed.

As mentioned previously, sed can be invoked by sending data through a pipe to it as follows:

```
[amrood]$ cat /etc/passwd | sed
Usage: sed [OPTION]... {script-only-script} [input-file]...
-n, --quiet, --silent
   suppress automatic printing of pattern space
-e script, --expression=script
.........
```

The cat command dumps the contents of /etc/passwd to sed through the pipe into sed's pattern space. The pattern space is the internal work buffer that sed uses to do its work.

### The sed General Syntax

Following is the general syntax for sed

```
/pattern/action
```

Here, pattern is a regular expression, and action is one of the commands given in the following table. If pattern is omitted, action is performed for every line as we have seen above.

The slash characters (/) that surround the pattern are required because they are used as delimiters.

| Range | Description |
|---|---|
| p | Prints the line |
| d | Deletes the line |
| s/pattern1/pattern2/ | Substitutes the first occurrence of pattern1 with pattern2. |

### Using Multiple sed Commands

You can use multiple sed commands in a single sed command as follows:

```
$ sed -e 'command1' -e 'command2' ... -e 'commandN' files
```

Here command1 through commandN are sed commands of the type discussed previously. These commands are applied to each of the lines in the list of files given by files.

Using the same mechanism, we can write above phone number example as follows:

```
$ sed -e 's/^[[:digit:]][[:digit:]][[:digit:]]//&/g' \
     -e 's/)[[:digit:]][[:digit:]][[:digit:]]//&/g' phone.txt
(555)555-1212
(555)555-1213
(555)555-1214
(666)555-1215
(666)555-1216
(777)555-1217
```

> Note: In the above example, instead of repeating the character class keyword `[[:digit:]]` three times, you replaced it with {3}, which means to match the preceding regular expression three times. Here I used \ to give line break you should remove this before running this command.

### Deleting All Lines with sed

Invoke sed again but this time tell sed to use the editing command delete line, denoted by the single letter d:

```
[amrood]$ cat /etc/passwd | sed 'd'
[amrood]$
```

Instead of invoking sed by sending a file to it through a pipe, you can instruct sed to read the data from a file, as in the following example.

The following command does exactly the same thing as the previous Try It Out, without the cat command:

```
[amrood]$ sed -e '1d' /etc/passwd
[amrood]$
```

### The sed Addresses

Sed also understands something called addresses. Addresses are either particular locations in a file or range where a particular editing command should be applied. When sed encounters no addresses, it performs its operations on every line in the file.

The following command adds a basic address to the sed command you've been using:

```
[amrood]$ cat /etc/passwd | sed '1d' | more
daemon:x:1:1:daemon:/usr/sbin:/bin/sh
bin:x:2:2:bin:/bin:/bin/sh
sys:x:3:3:sys:/dev:/bin/sh
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/bin/sh
man:x:6:12:man:/var/cache/man:/bin/sh
mail:x:8:8:mail:/var/mail:/bin/sh
news:x:9:9:news:/var/spool/news:/bin/sh
backup:x:34:34:backup:/var/backups:/bin/sh
[amrood]$
```

Notice that the number 1 is added before the delete edit command. This tells sed to perform the editing command on the first line of the file. In this example, sed will delete the first line of /etc/passwd and print the rest of the file.

### The sed Address Ranges

So what if you want to remove more than one line from a file? You can specify an address range with sed as follows:

```
[amrood]$ cat /etc/passwd | sed '1, 5d' | more
games:x:5:60:games:/usr/games:/bin/sh
man:x:6:12:man:/var/cache/man:/bin/sh
mail:x:8:8:mail:/var/mail:/bin/sh
news:x:9:9:news:/var/spool/news:/bin/sh
backup:x:34:34:backup:/var/backups:/bin/sh
[amrood]$
```

Above command would be applied on all the lines starting from 1 through 5. So it deleted first five lines.

Try out the following address ranges:

| Range | Description |
| :--- | :--- |
| '4,10d' | Lines starting from 4th till 10th are deleted |
| '10,4d' | Only 10th line is deleted, because sed does not work in reverse direction |
| '4,+5d' | This will match line 4 in the file, delete that line, continue to delete the next five lines and then cease its deletion and print the rest |
| '2,5!d' | This will delete everything except starting from 2nd till 5th line. |
| '1~3d' | This deletes the first line, steps over the next three lines, and then deletes the fourth line. Sed continues applying this pattern until the end of the file. |
| '2~2d' | This tells sed to delete the second line, step over the next line, delete the next line and repeat until the end of the file is reached. |
| '4,10p' | Lines starting from 4th till 10th are printed |
| '4,d' | This would generate syntax error. |
| ',10d' | This would also generate syntax error. |

Note: While using p action, you should use -n option to avoid repetition of line printing. Check the difference in between following two commands:

```
[amrood]$ cat /etc/passwd | sed -n '1,3p'
Check the above command without -n as follows:
[amrood]$ cat /etc/passwd | sed '1,3p'
```

### AWK COMMAND

awk is a pattern scanning and processing language. Its name comes from the last initials of the three authors: Alfred. V. Aho, Brian. W. Kernighan and Peter. J. Weinberger.

awk searches its input for patterns and performs the specified operation on each line or fields of the line, that contain those patterns. You can specify the pattern matching statements for awk either on the command line or by putting them in a file and using the -f program-file option.

**Syntax: awk program [file]**

Where, **program** is composed of one or more:

- pattern { action }

fields. Each input line is checked for a pattern match with the indicated action being taken on a match. This continues through the full sequence of patterns, then the next line of input is checked.

**Input** is divided into records and fields. The default record separator is <newline>, and the variable NR keeps the record count. The default field separator is whitespace, spaces and tabs, and the variable NF keeps the field count. Input field, FS, and record, RS, separators can be set at any time to match any single character. Output field, OFS and record, ORS, separators can also be changed to any single character, as desired. $n, where n is an integer, is used to represent the nth field of the input record, while $0 represents the entire input record.

**BEGIN** and **END** are special patterns matching the beginning of input, before the first field is read, and the end of input, after the last field is read, respectively.

Printing is allowed through the print, and formatted print, printf, statements.

Patterns may be regular expressions, arithmetic relational expressions, string-valued expressions, and boolean combinations of any of these. For the latter the patterns can be combined with the boolean operators below, using parentheses to define the combination:

- ||      or
- &&      and
- !       not

Comma separated patterns define the **range** for which the pattern is applicable, e.g.: /first/, /last/ selects all lines starting with the one containing **first** and continuing inclusively, through the one containing **last**.

To select lines 15 through 20 use the pattern range:

```
NR == 15, NR == 20
```
