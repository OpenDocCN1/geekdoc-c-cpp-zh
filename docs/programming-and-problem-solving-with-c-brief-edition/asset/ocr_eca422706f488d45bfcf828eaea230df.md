# Problem-Solving Case Study

# Displaying a Name in Multiple Formats

PROBLEM: You are beginning to work on a problem that needs to output names in several formats along with the corresponding Social Security number. As a start, you decide to write a short C++ program that takes a Social Security number as input and displays them in the different formats so you can be certain that all of your string expressions are correct.

INPUT: The Social Security number and a name in three parts, on file name .dat, each separated by one or more whitespace characters.

OUTPUT: The name is to be written in four different formats on file name . out:

+   1. First name, middle name, last name, Social Security number
+   2. Last name, first name, middle name, Social Security number
+   3. Last name, first name, middle initial, Social Security number
+   4. First name, middle initial, last name

DISCUSSION: You could easily type the Social Security number and the name in the four formats as string literals in the code, but the purpose of this exercise is to develop and test the string expressions that you need for the larger problem. The problem statement doesn't say in which order the parts of the name are entered on the file, but it does say that they are separated by whitespace. You assume that they are in first name, middle name or initial, and last name order. Because the data are on a file, you don't need to prompt for the values. Once you have the Social Security number and the name, you just write them out in the various formats.

ASSUMPTION: The name is in first, middle, and last order on the file.

# Main Module

+   Open files
+   Get Social Security number
+   Get name
+   Write data in proper formats
+   Close files

# Open Files

+   Open inData
+   Open OutData

The “Get Social Security number” step can be directly implemented by reading into the string variable. Thus it doesn’t require expansion at Level 1 of our design.

# Get Name

+   Get first name
+   Get middle name or initial
+   Get last name