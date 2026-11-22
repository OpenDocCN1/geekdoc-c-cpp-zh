```
int main()
{
    Student aStudent;
    Student anotherStudent;
    aStudent.setLastName("Smith");
    aStudent.setIDNum(3456);
    aStudent.setGradePointAverage(3.5);
    anotherStudent.setLastName("Wesson");
    anotherStudent.setIDNum(34567);
    anotherStudent.setGradePointAverage(4.5);
    anotherStudent.displayStudentData();
    return 0;
}
```

Figure 7-8 (continued)

![](bbox=[0.19, 0.39, 0.68, 0.5])

Figure 7-9 Output of the program in Figure 7-8

39 Many C++ programmers prefer to place the public section members first in a class definition in a class definition. The reason programmers then see the public members first when they use the class. Use the style you prefer.

You can use the access specifiers public and private as many times as you want in a class definition—for example, two private members, followed by one public member, followed by two more private members. It’s better style, however, to group the private and public members together.

In the Student class functions in Figure 7-8, notice that the fields idNum, lastName, and gradePointAverage never need to be passed into the functions as arguments. The functions have direct access to these fields because both the fields and functions belong to the same class. Similarly, the functions that provide values for the fields never need to return values anywhere; as members of the same class, the functions have direct access to the fields in the class.

# TTF TWO TRUTHS AND A LIE: IMPLEMENTING FUNCTIONS IN A CLASS

+   1. Fields and function prototypes are stored in a class’s implementation section and a class’s function bodies are stored in its declaration section.
+   2. When you implement a function in a class, you precede the function name with the class name and the scope resolution operator (::).
+   3. You usually keep data private, yet gain the ability to alter it by creating public functions that assign values to a class’s private fields.

This statement is a lie. Fields and function prototypes are stored in a class’s declaration section, and a class’s function bodies are stored in its implementation section.