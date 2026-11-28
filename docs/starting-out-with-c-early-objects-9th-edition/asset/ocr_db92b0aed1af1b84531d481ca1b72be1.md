Test the new class functions with the same client program you wrote for Programming Challenge 15 in Chapter 8, modifying it to call the new functions. Be sure to use some descriptions that match bins in the array and some that do not.

As you did in the previous Bin Manager program, if an add or remove operation is successfully carried out, make the function return true. If it cannot be done—for example, because the string passed to it does not match any item description in the array—make the function return false. If the getQuantity function cannot locate any item whose description matches the one passed to it, make it return -1.

# 13. Using Files—Birthday List

Write a program that produces a list of stored names and birthdays in date order. It should use a 10-element array of structures or class objects that each holds two string variables, name and birthday. The program should fill the array elements by reading in the data from the birthdays.dat file located in the Chapter 9 programs folder on the book’s companion website. The file contains 20 lines with a person’s name on one line, followed by his birthday on the next line in the form mm/dd. Once the data has been read in and stored, the program should sort the array elements in ascending order of date and display the birthday list. Make the program modular with main calling different functions to read in the file data, perform the sort, and display the list.

# 14. Using Files—Birthday Look Up

Modify the program you wrote for Programming Challenge 13 so that after reading in the data from the birthdays.dat file it sorts the array elements alphabetically by the name field and then prints the names, prompting the user to enter the name of the person whose birthday they want to find. It should then locate and display that person’s birthday.

# 15. Using Files—String Selection Sort Modification

Modify the program you wrote for Programming Challenge 6 so it reads in the 20 strings from a file. The data can be found in the names.dat file located in the Chapter 9 programs folder on the book’s companion website.

# 16. Using Vectors—String Selection Sort Modification

Modify the program you wrote for Programming Challenge 15 so it stores the names in a vector of strings, rather than in an array of strings. Create the vector without specifying a size and then use the push_back member function to add an element holding each string to the vector as it is read in from a file. Instead of assuming there are always 20 strings, read in the strings and add them to the vector until there is no data left in the file. The data can be found in the names.dat file.