
The following program accomplishes this task.

## ch07/total.py

```
1 ##
2 # This program reads a file containing numbers and writes the numbers to
3 # another file, lined up in a column and followed by their total and average.
4 #
5 #
6 # Prompt the user for the name of the input and output files.
7 infileName = input("Input file name: ")
8 outputFileName = input("Output file name: ")
9 #
10 # Open the input and output files.
11 infile = open(infileName, "r")
12 outfile = open(outputFileName, "w")
13 #
14 # Read the input and write the output.
15 total = 0.0
16 count = 0
17
18 line = infile.readline()
19 while line != "" :
20     value = float(line)
21     outfile.write("%15.2f\n" % value)
22     total = total + value
23     count = count + 1
24
25     line = infile.readline()
26
27 # Output the total and average.
28 outfile.write("%15s\n" % "-------")
29 outfile.write("Total: %8.2f\n" % total)
30
31 avg = total / count
32 outfile.write("Average: %6.2f\n" % avg)
33
34 # Close the files.
35 infile.close()
36 outfile.close()
```

![](img/750b92790cdabe8df976962ba8bc905d_368_0.png)

- 1. What happens if you call infile = open("", "r")?
- 2. What happens if you call infile = open("input.txt", "w")?
- 3. What is wrong with the following code?
  ```
  outfile = open("output.txt", "w")
  outfile.write("Hello, World!")
  ```
- 4. What is wrong with the following code?
  ```
  infile = open("input.txt", "r")
  infile.close()
  line = infile.readline()
  while line != "" :
      print(line)
      line = infile.readline()
  print(infile.readline())
  ```
- 5. How can you modify the while loop in Section 7.1.2 to display the lines of text to the terminal in all uppercase?
- 6. How would we write the string "Hello, World!" to the output file in the following format?
Hello,
World!

**Practice It** Now you can try these exercises at the end of the chapter: R7.1, R7.2, P7.1.

### Backslashes in File Names

![](img/750b92790cdabe8df976962ba8bc905d_369_0.png)

When you specify a file name as a string literal, and the name contains backslash characters (as in a Windows file name), you must supply each backslash twice:
`infile = open('C:\\homework\\input.txt', 'r')`
A single backslash inside a quoted string is an **escape character** that is combined with the following character to form a special meaning, such as `\n` for a newline character. The `\\` combination denotes a single backslash.
When supplying a file name to a program, however, a program user should not type the backslash twice.

## 7.2 Text Input and Output

In the following sections, you will learn how to process files with complex contents, and you will learn how to cope with challenges that often occur with real data.

### 7.2.1 Iterating over the Lines of a File

You have seen how to read a file one line at a time. However, there is a simpler way. Python can treat an input file as though it were a container of strings in which each line comprises an individual string. To read the lines of text from the file, you can iterate over the file object using a for loop.
For example, the following loop reads all lines from a file and prints them:

You can iterate over a file object to read the lines of text in the file.

```
for line in infile :
    print(line)
```

At the beginning of each iteration, the loop variable `line` is assigned a string that contains the next line of text in the file. Within the body of the loop, you simply process the line of text. Here we print the line to the terminal.

There is one key difference between a file and a container, however. Once the file has been read, you cannot iterate over the file again without first closing and reopening the file.

As you saw in Section 7.1.2, each input line ends with a newline (`\n`) character. That is a bit unfortunate. For example, suppose we have an input file that contains a collection of words, stored one per line

```
spam
and
eggs
```

When the lines of input are printed to the terminal, they will be displayed with a blank line between each word:

```
spam
and
eggs
```

Remember, the print function prints its argument to the terminal and then starts a new line by printing a newline character. Because each line ends with a newline character, the second newline creates a blank line in the output.

Use the rstrip method to remove the newline character from a line of text.

Generally, the newline character must be removed before the input string is used. When the first line of the text file is read, the string line contains

```
[spam\n]
```

To remove the newline characters, apply the rstrip method to the string

```
line = line.rstrip()
```

which results in the new string

```
[spam]
```

By default, the rstrip method creates a new string in which all white space (blanks, tabs, and newlines) at the end of the string has been removed. For example, if there are two blank spaces following the word circus in the second line of text

```
[eggs   \n]
```

the rstrip method will remove not only the newline character but also the blank spaces

```
[eggs]
```

To remove specific characters from the end of a string, you can pass a string argument containing those characters to the rstrip method. For example, if we need to remove a period or question mark from the end of string, we can use the command

```
line = line.rstrip(".?")
```

See Table 1 for additional string methods that can be used to strip characters from a string and Table 2 for additional examples of their use.

| Method | Returns |
|---|---|
| s.lstrip()<br>s.lstrip(chars) | A new version of s in which white space (blanks, tabs, and newlines) is removed from the left (the front) of s. If provided, characters in the string chars are removed instead of white space. |
| s.rstrip()<br>s.rstrip(chars) | Same as lstrip except characters are removed from the right (the end) of s. |
| s.strip()<br>s.strip(chars) | Similar to lstrip and rstrip, except characters are removed from the front and end of s. |

| Statement | Result | Comment |
| :--- | :--- | :--- |
| string = "James\n" result = string.rstrip() | James | The newline character is stripped from the end of the string. |
| string = "James \n" result = string.rstrip() | James | Blank spaces are also stripped from the end of the string. |
| string = "James\n" result = string.rstrip("\n") | James | Only the newline character is stripped. |
| name = " Mary " result = name.strip() | Mary | The blank spaces are stripped from the front and end of the string. |
| name = " Mary " result = name.lstrip() | Mary | The blank spaces are only stripped from the front of the string. |

### 7.2.2 Reading Words

Sometimes you may need to read the individual words from a text file. For example, suppose our input file contains two lines of text

```
Mary had a little lamb,
whose fleece was white as snow.
```

that we would like to print to the terminal, one word per line

```
Mary
had
a
little
...
```

Because there is no method for reading a word from a file, you must first read a line and then split it into individual words. This can be done using the split method:

```
wordList = line.split()
```

The split method returns the list of substrings that results from splitting the string at each blank space. For example, if line contains the string

```
line = Mary   had   a   little   lamb,
```

it will be split into 5 substrings that are stored in a list in the same order in which they occur in the string:

![](img/750b92790cdabe8df976962ba8bc905d_371_0.png)

Use the split method to split a string into individual words.

The blank spaces are not part of the substrings. They only act as the delimiters for where the string will be split. After splitting the string, you can iterate over the list of substrings to print the individual words

```
for word in wordList :
    print(word)
```

Notice that the last word in the line contains a comma. If we only want to print the words contained in the file without punctuation marks, then we can strip those from the substrings using the rstrip method introduced in the previous section:

```
word = word.rstrip(".,?!")
```

The complete solution for our original task is:

```
inputFile = open("lyrics.txt", "r")
for line in inputFile :
    line = line.rstrip()
    wordList = line.split()
    for word in wordList :
        word = word.rstrip(".,?!")
        print(word)
inputFile.close()
```

The split method treats consecutive blank spaces as a single delimiter. Thus, if the string contains multiple spaces between some or all of the words,

![](img/750b92790cdabe8df976962ba8bc905d_372_0.png)

line.split() would still result in the same five substrings:

```
"Mary" "had" "a" "little" "lamb,"
```

By default, the split method uses white space characters as the delimiter. You can also split a string using a different delimiter. For example, if the words were separated by a colon instead of blank spaces,

![](img/750b92790cdabe8df976962ba8bc905d_372_1.png)

we can specify the colon as the delimiter to be used by the split method. The statement substrings = line.split(":") splits the string into the four substrings

```
"apples" "pears" "oranges" "grapes"
```

Note that when a delimiter is passed as an argument, consecutive delimiters are not treated as a single one, as was the case when no argument was supplied. Thus, the string

![](img/750b92790cdabe8df976962ba8bc905d_372_2.png)

would result in four substrings, with an empty string corresponding to the “word” between the two consecutive colons:

```
"apples" "pears" "" "grapes"
```

Table 3 provides additional methods for splitting strings.
