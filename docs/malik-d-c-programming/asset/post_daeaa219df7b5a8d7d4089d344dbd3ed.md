
The statement in Line 12 outputs the value of miles in five columns. Because miles has only three digits, only three columns are needed to output its value. Therefore, the first two columns are left blank in the second line of output.

The statement in Line 13 sets the output of floating-point numbers to two decimal places. The statement in Line 14 outputs the value of miles in the first five columns, the value of speed in the next five columns, the value of hours in the next six columns, and the value of error in the next seven columns. Because hours contains four digits and a decimal point, five columns are required to output the value of hours. Also, because the setw function sets the output of hours in six columns, the first column is left blank. Similarly, the value of error is output in seven columns leaving the first three columns blank. The fourth line of output is blank because the manipulator endl appears twice in the statement in Line 14.

The statement in Line 15 outputs the values of speed in the first five columns, miles in the next five columns, the value of hours in the next four columns, and error in the following seven columns, creating the fifth line of output. Note that to output the value of hours at least five columns are required, but the program only specifies four columns, so the output of hours is expanded to the required number of columns. Also note that after printing the value of miles, the value of hours is printed at the current cursor position (see the fifth line of output).

The statement in Line 16 sets the output of miles in two columns. However, the value of miles contains three digits, so the value of miles is expanded to the right number of columns. After printing the value of miles, the value of hours is printed in the next six columns followed by the value of error in the next seven columns.

The statement in Line 17 sets the output of miles in two columns. However, the value of miles contains three digits, so the value of miles is expanded to the right number of columns. After printing the value of miles, the value of the string "error" is printed in the next seven columns followed by the value of error. Because to output the value of error the number of columns is not specified, after printing the string "error" the value of error is printed (see the last line of output).

## Additional Output Formatting Tools

In the previous section, you learned how to use the manipulators setprecision, fixed, and showpoint to control the output of floating-point numbers and how to use the manipulator setw to display the output in specific columns. Even though these manipulators are adequate to produce an elegant report, in some situations, you may want to do more. In this section, you will learn additional formatting tools that give you more control over your output.

### setfill Manipulator

Recall that in the manipulator setw, if the number of columns specified exceeds the number of columns required by the expression, the output of the expression is right-justified and the unused columns to the left are filled with spaces. The output stream variables can use the manipulator `setfill` to fill the unused columns with a character other than a space.

The syntax to use the manipulator `setfill` is:

```cpp
ostreamVar << setfill(ch);
```

where `ostreamVar` is an output stream variable and `ch` is a character. For example, the statement:

```cpp
cout << setfill('*');
```

sets the fill character to `'*'` on the standard output device.

To use the manipulator `setfill`, the program must include the header file `iomanip`.

The program in Example 3-13 illustrates the effect of using `setfill` in a program.

### EXAMPLE 3-13

```cpp
//Example: This program illustrates how the function
//setfill works.

#include <iostream>
#include <string>
#include <iomanip> //Line 3

using namespace std; //Line 4

int main()
{
    string name = "Jessica"; //Line 6
    double gpa = 3.75; //Line 7
    int scholarship = 7850; //Line 9

    cout << "123456789012345678901234567890" << endl; //Line 10
    cout << fixed << showpoint << setprecision(2); //Line 11

    cout << setw(10) << name << setw(7) << gpa
         << setw(8) << scholarship << endl; //Line 12

    cout << setfill('*'); //Line 13
    cout << setw(10) << name << setw(7) << gpa
         << setw(8) << scholarship << endl; //Line 14

    cout << setw(10) << name << setfill('*')
         << setw(7) << gpa
         << setw(8) << scholarship << endl; //Line 15

    cout << setw(10) << setfill('@') << name
     << setw(7) << setfill('#') << gpa
     << setw(8) << setfill('^') << scholarship
     << endl;        //Line 16

    cout << setfill(' ');        //Line 17
    cout << setw(10) << name << setw(7) << gpa
     << setw(8) << scholarship << endl; //Line 18
                                        //Line 19
return 0;        //Line 20
}
```

### Sample Run

```
123456789012345678901234567890
Jessica 3.75 7850
***Jessica***3.75*****7850
***Jessica***3.75*****7850
@@Jessica@@@3.75^^^^7850
Jessica 3.75 7850
```

The statements in Lines 7, 8, and 9 declare and initialize the variables name, gpa, and scholarship to "Jessica", 3.75, and 7850, respectively. The output of the statement in Line 10—the first line of output—shows the column position when the subsequent statements output the values of the variables. The statement in Line 11 sets the output of decimal numbers in a fixed decimal format with a decimal point with two decimal places. The statement in Line 12 outputs the value of name in ten columns, the value of gpa in seven columns, and the value of scholarship in eight columns. In this statement, the filling character is the blank character, as shown in the second line of output.

The statement in Line 13 sets the filling character to *. The statement in Line 14 outputs the value of name in ten columns, the value of gpa in seven columns, and the value of scholarship in eight columns. Because "Jessica" is a string of length 7 and ten columns are assigned to output its value, the first three columns are unused and are, therefore, filled by the filling character *. Similarly, the columns unused by the values of gpa and scholarship are filled by *.

The output of the statement in Line 15—the fourth line of output—is similar to the output of the statement in Line 14, except that the filling character for gpa and scholarship is #. In the output of the statement in Line 16 (the fifth line of output), the filling character for name is @, the filling character for gpa is #, and the filling character for scholarship is ^. The manipulator setfill sets these filling characters.

The statement in Line 17 sets the filling character to blank. The statement in Line 18 outputs the values of name, gpa, and scholarship using the filling character blank, as shown in the sixth line of output.

### left and right Manipulators

Recall that if the number of columns specified in the setw manipulator exceeds the number of columns required by the next expression, the default output is right-justified. Sometimes, you might want the output to be left-justified. To left-justify the output, you use the manipulator left.

The syntax to set the manipulator left is:

```cpp
ostreamVar << left;
```

where ostreamVar is an output stream variable. For example, the following statement sets the output to be left-justified on the standard output device:

```cpp
cout << left;
```

You can disable the manipulator left by using the stream function unsetf. The syntax to disable the manipulator left is:

```cpp
ostreamVar.unsetf(ios::left);
```

where ostreamVar is an output stream variable. Disabling the manipulator left returns the output to the settings of the default output format. For example, the following statement disables the manipulator left on the standard output device:

```cpp
cout.unsetf(ios::left);
```

The syntax to set the manipulator right is:

```cpp
ostreamVar << right;
```

where ostreamVar is an output stream variable. For example, the following statement sets the output to be right-justified on the standard output device:

```cpp
cout << right;
```

> NOTE On some compilers, the statements cout << left; and cout << right; might not work. In this case, you can use cout.setf(ios::left); in place of cout << left; and cout.setf(ios::right); in place of cout << right;.

The program in Example 3-14 illustrates the effect of the manipulators left and right.

### EXAMPLE 3-14

```cpp
//Example: left justification
#include <iostream>
#include <string>
#include <iomanip>       //Line 1
                                      //Line 2
                                      //Line 3
```
