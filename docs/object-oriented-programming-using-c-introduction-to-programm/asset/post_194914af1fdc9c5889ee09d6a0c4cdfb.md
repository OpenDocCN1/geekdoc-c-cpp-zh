
![](img/931ae0131a3043a96531f0f62c6ccd8c_450_0.png)

Figure 9-31 Typical execution of program in Figure 9-30 using a Classroom object without an explicitly defined operator=()

At the first closing curly brace in the program in Figure 9-30, the anotherClass object goes out of scope and the memory reserved for the oneClass object's student list is released by the Classroom destructor function. That means the student pointer in the oneClass object is pointing to deallocated memory. When you use the display() function with the oneClass object for the second time (in the second shaded statement in Figure 9-30, at the end of the main() function), the student list is not printed. Most compilers issue an error message, and the result, as shown in Figure 9-31, is an empty, invalid list of students.

You can avoid the preceding problem by overloading the = operator so the two Classroom objects' student list pointers don't point to the same memory when an assignment is made. As shown in the shaded function in Figure 9-32, when a Classroom is copied to another using the = operator, you deallocate the memory that holds the first object's student list, allocate new memory for the list, and then copy the second object's list to the first. Additionally, you copy the integer variables that hold the grade level and number of students. When you insert the overloaded operator=() function (and its prototype) into the Classroom class, the output of the main() program looks like Figure 9-33. Notice that the copied list of student names is correct in the final output for the first object, after the second object has been destroyed.

19 In Visual Studio, the program in Figure 9-30 produces a dialog box that tells you the program has stopped working. You can click the Debug button to press a button to close the dialog box.

```cpp
#include<iostream>
#include<string>
using namespace std;
class Classroom
{
    private:
        string* student;
        int numStudents;
        int gradeLevel;
    public:
        Classroom();
        ~Classroom();
        void display();
        Classroom operator=(Classroom&);
};
Classroom::Classroom()
{
    int x;
    cout << "What grade level is this class? ";
    cin >> gradeLevel;
    cout << "How many students in this class? ";
    cin >> numStudents;
    student = new string[numStudents];
    for(x = 0; x < numStudents; ++x)
    {
        cout << "Please enter the student's name ";
        cin >> student[x];
    }
}
Classroom::~Classroom()
{
    delete [] student;
}
void Classroom::display()
{
    int x;
    cout << "Grade " << gradeLevel <<
        " class list: " << endl;
    for(x = 0; x < numStudents; ++x)
        cout << student[x] << endl;
}
Classroom Classroom::operator=(Classroom& aClassroom)
{
    int x;
    gradeLevel = aClassroom.gradeLevel;
    numStudents = aClassroom.numStudents;
    delete [] student;
    student = new string[numStudents];
    for(x = 0; x < aClassroom.numStudents; ++x)
    {
        student[x] = aClassroom.student[x];
    }
    return *this;
}
```

Figure 9-32 Classroom class with overloaded operator=() and program that demonstrates it (continued)

```cpp
int main()
{
    Classroom oneClass;
    Classroom anotherClass;
    cout << endl <<
    "The original classroom before assignment:" << endl;
    oneClass.display();
    cout << endl << "The second classroom ";
    anotherClass.display();
    oneClass = anotherClass;
    cout << "The original classroom after assignment:" << endl;
    oneClass.display();
    cout << endl <<
    "After the second class has gone out of scope:" << endl;
    oneClass.display();
    return 0;
}
```

Figure 9-32 (continued)

![](img/931ae0131a3043a96531f0f62c6ccd8c_452_0.png)

Figure 9-33 Output of program in Figure 9-32

## TWO TRUTHS AND A LIE: OVERLOADING THE = OPERATOR

- 1. Unlike the other operators, if you don't define the = operator, C++ provides a definition for you.
- 2. The most common time you overload the = operator is when you intend to use it to assign the value of every field of the object on the right of the = operator to each corresponding field of the object on the = operator's left.
- 3. If a class contains data fields that are pointers, you should create a custom operator=() function.

The correct answer is "Lie". Unlike the other operators, if you don't define the = operator, C++ does not provide a definition for you. If you attempt to use the = operator on objects of a class that does not overload the operator, you receive an error message from your compiler.

## OVERLOADING [ ] AND ( )

C++ provides two special operators, the subscript operator and the parenthesis operator, that can be used as adjuncts to the more conventional operators.

When you overload operator[]() for a class, the parameter is not an int, as it is when you access an array element. When you access a subscript, you can create the operator type you need.

The subscript operator, operator[](), is declared like any other function, but called in a manner similar to accessing an array element. As with every other operator, you can include any instructions you want within an operator[]() function. Typically, you might use this function to access an element of a class, or to perform a task that both requires an argument and does not quite fit into another operator's usual meaning.

For example, suppose you have overloaded the Classroom class operator=() to accept a Classroom parameter, as shown in Figure 9-32, so you can assign one Classroom to another. You might also choose to overload the same operator to accept an integer parameter so you can use the assignment operator to change a Classroom's grade level with a statement such as oneClassroom = 7;

```cpp
Classroom& Classroom::operator=(int grade)
{
    gradeLevel = grade;
    return *this;
}
```

Figure 9-34 Overloaded operator=() function that accepts an integer

Now, suppose you wanted to create a third overloaded operator=() function that also accepts an integer. Perhaps you want to use this function to change the number of students in a class, or, in a class with more data, to change some other value. You cannot create two functions

with the same signature; they would be ambiguous. In a case like this, you can choose to use the operator[]() function.

Figure 9-35 shows an overloaded operator[]() function that accepts an integer parameter that changes the number of students in a class. If the number of students is greater than the existing number of students, the function creates a temporary string pointer and assigns enough memory to it to hold names for all the existing students as well as the new students in the class. The existing students are copied to the temporary area, then the remainder of the area is filled with new student names entered by the user. The existing student memory is deleted and a new block of memory that is large enough for all the students is allocated. Then the student names in the temporary block of memory are copied to the student class field, and the temporary memory is released. Finally, the number of students in the Classroom is updated and the revised object is returned.

```cpp
Classroom& Classroom::operator[](int num)
{
    int x;
    string* temp;
    if(num > numStudents)
    {
        temp = new string[num];
        for(x = 0; x < numStudents; ++x)
            temp[x] = student[x];
        for(x = numStudents; x < num; ++x)
        {
            cout << "Please enter the student's name ";
            cin >> temp[x];
        }
        delete [] student;
        student = new string[num];
        for(x = 0; x < num; ++x)
            student[x] = temp[x];
        delete [] temp;
    }
    numStudents = num;
    return *this;
}
```

Figure 9-35 An overloaded operator[]() function for the Classroom class

> 99 If the number of students assigned using the [] operator in Figure 9-35 is less than the existing number of students, the extra students simply will not be displayed. A more sophisticated function would probably prompt the user for guidance on which students to remove. This example is kept short so you can more easily follow its logic.

The instructions written in the overloaded operator[]() function could have performed any set of tasks. If an overloaded operator function that accepts an integer parameter to change
