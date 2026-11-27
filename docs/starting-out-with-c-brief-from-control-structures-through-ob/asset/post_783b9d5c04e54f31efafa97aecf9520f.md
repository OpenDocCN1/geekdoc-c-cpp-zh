
- 12.14 Briefly describe what each of the following statements does:
  - `file.seekp(100L, ios::beg);`
  - `file.seekp(-10L, ios::end);`
  - `file.seekg(-25L, ios::cur);`
  - `file.seekg(30L, ios::cur);`

- 12.15 Describe the mode that each of the following statements causes a file to be opened in:
  - `file.open("info.dat", ios::in | ios::out);`
  - `file.open("info.dat", ios::in | ios::app);`
  - `file.open("info.dat", ios::in | ios::out | ios::ate);`
  - `file.open("info.dat", ios::in | ios::out | ios::binary);`

See the Student CD for the High Adventure Travel Part 3 Case Study.

## Review Questions and Exercises

### Short Answer

- 1. What capability does the `fstream` data type provide that the `ifstream` and `ofstream` data types do not?
- 2. Which file access flag do you use to open a file when you want all output written to the end of the file's existing contents?
- 3. Assume that the file `data.txt` already exists, and the following statement executes. What happens to the file?
- `fstream file("data.txt", ios::out);`
- 4. How do you combine multiple file access flags when opening a file?
- 5. Should file stream objects be passed to functions by value or by reference? Why?
- 6. Under what circumstances is a file stream object's `ios::failbit` bit set? What member function reports the state of this bit?
- 7. Under what circumstances is a file stream object's `ios::eofbit` bit set? What member function reports the state of this bit?
- 8. Under what circumstances is a file stream object's `ios::badbit` bit set? What member function reports the state of this bit?
- 9. How do you read the contents of a text file that contains whitespace characters as part of its data?
- 10. What arguments do you pass to a file stream object's `write` member function?
- 11. What arguments do you pass to a file stream object's `read` member function?
- 12. What type cast do you use to convert a pointer from one type to another?
- 13. What is the difference between the `seekg` and `seekp` member functions?
- 14. How do you get the byte number of a file's current read position? How do you get the byte number of a file's current write position?
- 15. If a program has read to the end of a file, what must you do before using either the `seekg` or `seekp` member functions?
- 16. How do you determine the number of bytes that a file contains?
- 17. How do you rewind a sequential-access file?

### Fill-in-the-Blank

- 18. The _____ file stream data type is for output files, input files, or files that perform both input and output.
- 19. If a file fails to open, the file stream object will be set to _____.
- 20. The same formatting techniques used with _____ may also be used when writing data to a file.
- 21. The _____ member function reads a line of text from a file.
- 22. The _____ member function reads a single character from a file.
- 23. The _____ member function writes a single character to a file.
- 24. _____ files contain data that is unformatted and not necessarily stored as ASCII text.
- 25. _____ files contain data formatted as _____.
- 26. A(n) _____ is a complete set of data about a single item and is made up of _____.
- 27. In C++, _____ provide a convenient way to organize data into fields and records.
- 28. The _____ member function writes “raw” binary data to a file.
- 29. The _____ member function reads “raw” binary data from a file.
- 30. The _____ operator is necessary if you pass anything other than a pointer-to-char as the first argument of the two functions mentioned in questions 26 and 27.
- 31. In the _____ file access, the contents of the file are read in the order they appear in the file, from the file’s start to its end.
- 32. In _____ file access, the contents of a file may be read in any order.
- 33. The _____ member function moves a file’s read position to a specified byte in the file.
- 34. The _____ member function moves a file’s write position to a specified byte in the file.
- 35. The _____ member function returns a file’s current read position.
- 36. The _____ member function returns a file’s current write position.
- 37. The _____ mode flag causes an offset to be calculated from the beginning of a file.
- 38. The _____ mode flag causes an offset to be calculated from the end of a file.
- 39. The _____ mode flag causes an offset to be calculated from the current position in the file.
- 40. A negative offset causes the file’s read or write position to be moved _____ in the file from the position specified by the mode.

### Algorithm Workbench

- 41. Write a statement that defines a file stream object named `player`. The object will be used for both output and input.
- 42. Write two statements that use a file stream object named people to open a file named people.dat. (Show how to open the file with a member function and at the definition of the file stream object.) The file should be opened for output.
- 43. Write two statements that use a file stream object named pets to open a file named pets.dat. (Show how to open the file with a member function and at the definition of the file stream object.) The file should be opened for input.
- 44. Write two statements that use a file stream object named places to open a file named places.dat. (Show how to open the file with a member function and at the definition of the file stream object.) The file should be opened for both input and output.
- 45. Write a program segment that defines a file stream object named employees. The file should be opened for both input and output (in binary mode). If the file fails to open, the program segment should display an error message.
- 46. Write code that opens the file data.txt for both input and output, but first determines if the file exists. If the file does not exist, the code should create it, then open it for both input and output.
- 47. Write code that determines the number of bytes contained in the file associated with the file stream object dataFile.
- 48. The infoFile file stream object is used to sequentially access data. The program has already read to the end of the file. Write code that rewinds the file.

### True or False

- 49. T F Different operating systems have different rules for naming files.
- 50. T F fstream objects are only capable of performing file output operations.
- 51. T F ofstream objects, by default, delete the contents of a file if it already exists when opened.
- 52. T F ifstream objects, by default, create a file if it doesn't exist when opened.
- 53. T F Several file access flags may be joined by using the | operator.
- 54. T F A file may be opened in the definition of the file stream object.
- 55. T F If a file is opened in the definition of the file stream object, no mode flags may be specified.
- 56. T F A file stream object's fail member function may be used to determine if the file was successfully opened.
- 57. T F The same output formatting techniques used with cout may also be used with file stream objects.
- 58. T F The >> operator expects data to be delimited by whitespace characters.
- 59. T F The getline member function can be used to read text that contains whitespaces.
- 60. T F It is not possible to have more than one file open at once in a program.
- 61. T F Binary files contain unformatted data, not necessarily stored as text.
- 62. T F Binary is the default mode in which files are opened.
- 63. T F The tellp member function tells a file stream object which byte to move its write position to.
- 64. T F It is possible to open a file for both input and output.

### Find the Error

Each of the following programs or program segments has errors. Find as many as you can.

- 65. 
```cpp
fstream file(ios::in | ios::out);
file.open("info.dat");
if (!file)
{
    cout << "Could not open file.\n";
}
```

- 66. 
```cpp
ofstream file;
file.open("info.dat", ios::in);
if (file)
{
    cout << "Could not open file.\n";
}
```

- 67. 
```cpp
fstream file("info.dat");
if (!file)
{
    cout << "Could not open file.\n";
}
```

- 68. 
```cpp
fstream dataFile("info.dat", ios::in | ios::binary);
int x = 5;
dataFile << x;
```

- 69. 
```cpp
fstream dataFile("info.dat", ios::in);
int x;
while (dataFile.eof())
{
    dataFile >> x;
    cout << x << endl;
}
```

- 70. 
```cpp
fstream dataFile("info.dat", ios::in);
char line[81];
dataFile.getline(line);
```

- 71. 
```cpp
fstream dataFile("info.dat", ios::in);
char stuff[81];
dataFile.get(stuff);
```

- 72. 
```cpp
fstream dataFile("info.dat", ios::in);
char stuff[81] = "abcdefghijklmnopqrstuvwxyz";
dataFile.put(stuff);
```

- 73. 
```cpp
fstream dataFile("info.dat", ios::out);
struct Date
{
    int month;
    int day;
    int year;
};
Date dt = { 4, 2, 98 };
dataFile.write(&dt, sizeof(int));
```
