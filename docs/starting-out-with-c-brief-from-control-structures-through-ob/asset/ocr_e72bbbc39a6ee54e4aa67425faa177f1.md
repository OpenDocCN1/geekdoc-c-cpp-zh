+   12.14 Briefly describe what each of the following statements does:
+   `file.seekp(100L, ios::beg);`
+   `file.seekp(-10L, ios::end);`
+   `file.seekg(-25L, ios::cur);`
+   `file.seekg(30L, ios::cur);`

+   12.15 Describe the mode that each of the following statements causes a file to be opened in:
+   `file.open("info.dat", ios::in | ios::out);`
+   `file.open("info.dat", ios::in | ios::app);`
+   `file.open("info.dat", ios::in | ios::out | ios::ate);`
+   `file.open("info.dat", ios::in | ios::out | ios::binary);`

See the Student CD for the High Adventure Travel Part 3 Case Study.

# Review Questions and Exercises

# Short Answer

+   1. What capability does the `fstream` data type provide that the `ifstream` and `ofstream` data types do not?
+   2. Which file access flag do you use to open a file when you want all output written to the end of the file's existing contents?
+   3. Assume that the file `data.txt` already exists, and the following statement executes. What happens to the file?
+   `fstream file("data.txt", ios::out);`
+   4. How do you combine multiple file access flags when opening a file?
+   5. Should file stream objects be passed to functions by value or by reference? Why?
+   6. Under what circumstances is a file stream object's `ios::hardfail` bit set? What member function reports the state of this bit?
+   7. Under what circumstances is a file stream object's `ios::eofbit` bit set? What member function reports the state of this bit?
+   8. Under what circumstances is a file stream object's `ios::badbit` bit set? What member function reports the state of this bit?
+   9. How do you read the contents of a text file that contains whitespace characters as part of its data?
+   10. What arguments do you pass to a file stream object's `write` member function?
+   11. What arguments do you pass to a file stream object's `read` member function?
+   12. What type cast do you use to convert a pointer from one type to another?
+   13. What is the difference between the `seekg` and `seekp` member functions?
+   14. How do you get the byte number of a file's current read position? How do you get the byte number of a file's current write position?
+   15. If a program has read to the end of a file, what must you do before using either the `seekg` or `seekp` member functions?
+   16. How do you determine the number of bytes that a file contains?
+   17. How do you rewind a sequential-access file?