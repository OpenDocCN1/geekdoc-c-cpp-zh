+   3. Write a prompting output statement and then an input statement that reads a name into a single string variable, name. The name is to be entered on one line, in the following format: first middle last.

+   4. Write the statements necessary to prompt for and input three floating-point values, and then output their average. For this exercise, assume that the user has no prior experience with computers and needs very detailed instructions. To help avoid errors, the user should enter each value separately.

+   5. Write the statements necessary to prompt for and input three floating-point values, and then output their average. For this exercise, assume that the user has plenty of experience with computers and needs minimal instructions. The user should enter all three values on one line.

+   6. Write the declarations and input statements necessary to read each of the following sets of data values into variables of the appropriate types. You choose the names of the variables. In some cases, punctuation marks or special symbols must be skipped.
+   
+   a. 100 A 98.6
+   b. February 23 March 19
+   c. 19, 25, 103.876
+   d. A a B b
+   e. $56.45

+   7. Write a single input statement that reads the following lines of data into the variables streetNum, street1, street2, town, state, and zip.
+   
+   782 Maple Avenue
+   Blithe, CO 56103

+   8. Write the statements necessary to prepare a file called temperatures.dat for reading as an ifstream called temps.

+   9. The file temperatures.dat contains a list of six temperatures, arranged one per line. Assuming that the file has already been prepared for reading, as described in Exercise 8, write the statements to read in the data from the file and print out the average temperature. You will also need to declare the necessary float variables to accomplish this task.

+   10. Fill in the blanks in the following program:

```
#include <iostream>

using namespace std;

______ inData;
______ outData;

const float PI = 3.14159265;
float radius;
float circumference;
float area;

int main()
{
______ ("inData.dat");
______ ("outData.dat");
______ >> radius;
```