```
while char != "":
    Process character:
        char = inputFile.read(1)
```

Note that the read method will read and return the newline characters that terminate the individual lines as they are encountered.

Let us write a simple program that counts the number of times each letter of the English alphabet occurs in the lyrixs.txt file from the previous section. Because there are 26 letters of the alphabet for which we must maintain a count, we can use a list of 26 counters represented by integer values.

```
letterCounts = [0] * 26 # Create a list with 26 elements initialized to 0.
```

The number of occurrences for letter "A" will be maintained in counts[0], the count for letter "B" in counts[1] and so on all the way through counts[25] for letter "Z".

Instead of using a large if/elif/else statement, we can use the ord function (see Special Topic 2.4) to return the Unicode value for each letter. The uppercase letters have codes in sequential order, from 65 for the letter A through 90 for the letter Z. By subtracting the code for the letter A, one obtains a value between 0 and 25 that can be used as an index to the letter counts list:

```
code = ord(char) - ord("A")
letterCounts[code] = letterCounts[code] + 1
```

Note that all lowercase letters must be converted to uppercase before they are counted. The program that solves this task is provided below. In Self Check 11, you are asked to extend the program to print the results.

```
letterCounts = [0] * 26
inputFile = open("lyrics.txt", "r")
char = inputFile.read(1)
while char != "":
    char = char.upper() # Convert the character to uppercase.
    if char >= "A" and char <= "Z": # Make sure the character is a letter.
        code = ord(char) - ord("A")
        letterCounts[code] = letterCounts[code] + 1
inputFile.close()
```

# ## 7.2.4 Reading Records

A text file can contain a collection of **data records** in which each record consists of multiple fields. For example, a file containing student data may consist of records composed of an identification number, full name, address, and class year. A file containing bank account transactions may contain records composed of the transaction date, description, and amount.

When working with text files that contain data records, you generally have to read the entire record before you can process it:

+   **For each record in the file**
+   **Read the entire record.**
+   **Process the record.**

The organization or format of the records can vary, however, making some formats easier to read than others. Consider a simple example of a file with population data from the CIA Fact Book site (https://www.cia.gov/library/publications/the-world-fact-book/index.html). Each record consists of two fields: the name of a country and its