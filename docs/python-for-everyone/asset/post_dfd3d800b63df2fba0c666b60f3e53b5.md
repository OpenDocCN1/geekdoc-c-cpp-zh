
Here is a program that reads and processes data records that contain text and numbers.

# ch07/items.py

```
##
# This program reads a file whose lines contain items and prices, like this:
# item name 1: price 1
# item name 2: price 2
# ...
# Each item name is terminated with a colon.
# The program writes a file in which the items are left-aligned and the
# prices are right-aligned. The last line has the total of the prices.
#
#
# Prompt for the input and output file names.
inputFileName = input("Input file: ")
outputFileName = input("Output file: ")

# Open the input and output files.
inputFile = open(inputFileName, "r")
outputFile = open(outputFileName, "w")

# Read the input and write the output.
total = 0.0

for line in inputFile:
    # Make sure there is a colon in the input line, otherwise skip the line.
    if ":" in line:
        # Split the record at the colon.
        parts = line.split(":")

        # Extract the two data fields.
        item = parts[0]
        price = float(parts[1])

        # Increment the total.
        total = total + price

        # Write the output.
        outputFile.write("%-20s%10.2f\n" % (item, price))

# Write the total price.
outputFile.write("%-20s%10.2f\n" % ("Total:", total))

# Close the files.
inputFile.close()
outputFile.close()
```

- 7. Suppose the input file contains the line of text Hello, World! What are the values of word1 and word2 after this code executes?
  line = line.rstrip()
  parts = line.split(",")
  word1 = parts[0]
  word2 = parts[1]

- 8. Suppose the input file contains salary and name data as a single line of text
  995.0 Fred
  How do you extract the salary and the name?

- 9. Suppose the input file contains the single line of text
  666 6,995.00
  What are the values of x1 and x2 after the following code fragment?
  line = infile.readline()
  parts = line.split()
  x1 = float(parts[0])
  x2 = float(parts[1])

- 10. Your input file contains a sequence of numbers, stored one per line, but sometimes a value is not available and is marked as N/A. How can you read the numbers and skip over the markers?

- 11. How do you complete the sample program from Section 7.2.3 to print the 26 letters and their corresponding counts?

Practice It Now you can try these exercises at the end of the chapter: P7.2, P7.4, P7.5.

## Special Topic 7.1 Reading the Entire File

![](img/750b92790cdabe8df976962ba8bc905d_378_0.png)

There are two methods for reading an entire file. The call inputFile.read() returns a string with all characters in the file. The readlines method reads the entire contents of a text file into a list:

```
inputFile = open("sample.txt", "r")
listOfLines = inputFile.readlines()
inputFile.close()
```

Each element in the list returned by the readlines method is a string containing a single line from the file (including the newline character). Once the contents of the file are in the list, you can access lines in the list by position, as in listOfLines[2]. You can also iterate over the entire list:

```
for line in listOfLines:
    text = line.rstrip()
    print(text)
```

These methods are very useful when you need to load the contents of a small file. However, you should avoid using them for large files because they can require a large amount of memory to store all of the strings.

## Special Topic 7.2 Regular Expressions

![](img/750b92790cdabe8df976962ba8bc905d_378_1.png)

Regular expressions describe character patterns. For example, numbers have a simple form. They contain one or more digits. The regular expression describing numbers is [0-9]+. The set [0-9] denotes any digit between 0 and 9, and the + means "one or more".

The search commands of professional programming editors understand regular expressions. Moreover, several utility programs use regular expressions to locate matching text. A commonly used program that uses regular expressions is grep (which stands for "global regular expression print"). You can run grep from a command line environment. Grep is part of the UNIX operating system, and versions are available for Windows. It needs a regular expression and one or more files to search. When grep runs, it displays a set of lines that match the regular expression.

Suppose you want to find all magic numbers (see Programming Tip 2.2) in a file.

```
grep '[0-9].*' homework.py
```

lists all lines in the file homework.py that contain sequences of digits. That isn't terribly useful; lines with variable names x1 will be listed.

OK, you want sequences of digits that do *not* immediately follow letters:
grep "[A-Za-z][0-9]+" homework.py

The set [^A-Za-z] denotes any characters that are *not* in the ranges A to Z and a to z. This works much better, and it shows only lines that contain actual numbers.

The re standard module contains a special version of the split function that accepts a regular expression to describe delimiters (the blocks of text that separate words):

```
from re import split
line = "http://python.org"
regex = "[A-Za-z]+"
tokens = split(regex, line) # ["http", "python", "org"]
```

In this case, the string is split at all sequences of characters that are not letters.

For more information on regular expressions, consult one of the many tutorials on the Internet by pointing your search engine to "regular expression tutorial".

![](img/750b92790cdabe8df976962ba8bc905d_379_0.png)

## Character Encodings

A character (such as the letter A, the digit 0, the accented character é, the Greek letter π, the symbol f, or the Chinese character 丰) is encoded as a sequence of bytes. Each byte is a value between 0 and 255.

Unfortunately, the encoding is not uniform. In 1963, ASCII (the American Standard Code for Information Interchange) defined an encoding for 128 characters, which you can find in Appendix A. ASCII encodes all upper- and lowercase Latin letters and digits, as well as symbols such as + * %, as values between 0 and 127. For example, the code for the letter A is 65.

As different populations felt the need to encode their own alphabets, they designed their own codes. Many of them built upon ASCII, using the values in the range from 128 to 255 for their own language. For example, in Spain, the letter é was encoded as 233. But in Greece, the code 233 denoted the letter ι (a lowercase iota). As you can imagine, if a Spanish tourist named José sent an e-mail to a Greek hotel, this created a problem.

To resolve this issue, the design of Unicode was begun in 1987. As described in Computing and Society 2.2, each character in the world is given a unique integer value. However, there are still multiple encodings of those integers in binary. The most popular encoding is called UTF-8. It encodes each character as a sequence of one to four bytes. For example, an A is still 65, as in ASCII, but an é is 195 169.

The details of the encoding don't matter, as long as you specify that you want UTF-8 when you read and write a file.

As this book goes to print, the Windows and Macintosh operating systems have not yet made the switch to UTF-8. Python picks up the character encoding from the operating system (which in turn depends on the region in which the user lives). Unless you specifically request otherwise, the open function yields file objects that read and write files in that encoding. That's fine if your files contain only ASCII characters, or if the creator and the recipient use the same encoding. But if you need to process files with accented characters, Chinese characters, or special symbols, you should specifically request the UTF-8 encoding. Open a file with

```
infile = open("input.txt", "r", encoding="utf-8")
outfile = open("output.txt", "w", encoding="utf-8")
```

You may wonder why Python can't just figure out the character encoding. However, consider the string José. In UTF-8, that's 74 111 115 195 169. The first three bytes, for Jos, are in the ASCII range and pose no problem. But the next two bytes, 195 169, could be é in UTF-8 or Á; in the traditional Spanish encoding. The interpreter doesn't understand Spanish, and it can't decide which encoding to choose. Therefore, you should always specify the UTF-8 encoding when you exchange files with users from other parts of the world.
