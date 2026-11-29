# SEARCHING FOR A PATTERN - THE GREP COMMAND

grep means 'globally search a regular expression and print it'. The grep utility is used to search for generalized regular expressions occurring in Unix files.

Syntax: grep [options] regexp [file[s]]

# Common Options:

+   - -i ignore case while searching
+   - -c report only a count of the number of lines containing matches, not the matches themselves
+   - -v invert the search, displaying only lines that do not match
+   - -n display the line number along with the line on which a match was found
+   - -s work silently, reporting only the final status: 0, for match(es) found 1, for no matches 2, for errors
+   - -l list filenames, but not lines, in which matches were found

```
$grep computer file1
```

This will search the word 'computer' in the file 'file1' and if found, the lines containing the word 'computer' would be displayed on the screen.

We can search a pattern in more than one file.

```
$grep computer file1 file2
```

This will search the word 'computer' in the file 'file1' and 'file2' and if found, the lines containing it along with the file name where it occurred would be displayed.

If the pattern is more than one word, it need to be enclosed in the ''.

```
$grep 'computer is electronic device' -i -n file1 file2
```

This command searches for the pattern enclosed within ''. Here -i makes the searching case insensitive and -n makes to displays the number of occurrence along with the text.

The metacharacters like ?, * and [] may used while specifying the searching pattern using grep command.

```
$grep c???t file1
```

This command will display the lines containing five letter words whose first character is 'c' and last character 't'. Here each '?' indicates one character.

```
$grep m* file1
```