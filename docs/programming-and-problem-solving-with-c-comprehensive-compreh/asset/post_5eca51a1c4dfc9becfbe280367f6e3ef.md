
names must be unique within a block.

The declaration of the **MailingAddress** data type just specifies the form that variables of this type will have; it doesn't allocate any space in which to store member values. When we define variables of type **MailingAddress**, the C++ compiler allocates space within each of the variables that will hold the four members.

Notice, both in this example and in the syntax template, that a **struct** declaration ends with a semicolon. By now, you have learned not to put a semicolon after the right brace of a compound statement (block). However, the member list in a **struct** declaration is not considered to be a compound statement; the braces are simply required syntax in the declaration. A **struct** declaration, like all C++ declaration statements, must end with a semicolon.

Let's look at another example. We can use a **struct** to describe a student in a class. We want to store the student's first and last names, the overall grade-point average prior to this class, the grade on programming assignments, the grade on quizzes, the final exam grade, and the final course grade.

```
// Type declarations
enum GradeType {A, B, C, D, F};

struct StudentRec
{
    string      firstName;
    string      lastName;
    float       gpa;        // Grade-point average
    int         programGrade; // Assume 0..400
    int         quizGrade;    // Assume 0..300
    int         finalExam;    // Assume 0..300
    GradeType   courseGrade;
};

// Variable definitions
StudentRec firstStudent;
StudentRec student;
int grade;
```

In this example, **firstName**, **lastName**, **gpa**, **programGrade**, **quizGrade**, **finalExam**, and **courseGrade** are member names within the **struct** type **StudentRec**. These member names make up the member list. **firstName** and **lastName** are of type **string**. **gpa** is a **float** member. **programGrade**, **quizGrade**, and **finalExam** are **int** members. **courseGrade** is of an enumeration data type made up of the grades A through D and F.

Just as we saw with our **MailingAddress** example, none of the **struct** members are associated with memory locations until we declare a variable of the StudentRec type. StudentRec is merely a pattern for a struct (see FIGURE 10.4).

![](img/bd41361c8cd4e736eeb035c1237fbe0f_650_0.png)

FIGURE 10.4 Pattern for a Struct

## Accessing Individual Components

To access an individual member of a struct variable, you give the name of the variable, followed by a dot (period), and then the member name. This expression is called a member selector. The syntax template is

### MemberSelector

```
StructVariable . MemberName
```

This syntax for selecting individual components of a struct is often called dot notation. To access the grade-point average of firstStudent, we would write

```
firstStudent.gpa
```

To access the final exam score for a student, we would write

```
student.finalExam
```

The component of a **struct** accessed by the member selector is treated just like any other variable of the same type. It may be used in an assignment statement, passed as an argument, and so on. **FIGURE 10.5** shows the **struct** variable **student**, along with the member selector for each member. In this example, we assume that some processing has already taken place, so values are stored in some of the components.

Let's demonstrate the use of these member selectors. Using our **student** variable, the following function takes in a **student** record as a parameter; adds up the program grade, the quiz grade, and the final exam grade; and returns a letter grade as the result:

```
GradeType CalculateGrade(StudentRecord aStudent)
{
 int grade = student.finalExam + student.programGrade +
 student.quizGrade;
}
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_651_0.png)

**FIGURE 10.5** Struct Variable **student** with Member Selectors

```
if (grade >= 900)
 return A;
 else if (grade >= 800)
 return B;
 else if (grade >= 700)
 return C;
 else if (grade >= 600)
 return D;
 else
 return F;
}
```

## Aggregate Operations on Structs

In addition to accessing individual components of a **struct** variable, we can in some cases use **aggregate operations**. An aggregate operation is one that manipulates the **struct** as an entire unit.

> **Aggregate operation** An operation on a data structure as a whole, as opposed to an operation on an individual component of the data structure.

The following table summarizes the aggregate operations that C++ supports for **struct** variables:

| Aggregate Operation | Supported for Structs? |
| :--- | :--- |
| I/O | No |
| Assignment | Yes |
| Arithmetic | No |
| Comparison | No |
| Argument passage | Yes, by value or by reference |
| Return as a function's return value | Yes |

According to the table, one **struct** variable can be assigned to another. To do so, however, both variables must be declared to be of the same type. For example, given the declarations

```
StudentRec student;
StudentRec anotherStudent;
```

the statement

```
anotherStudent = student;
```

copies the entire contents of the **struct** variable **student** to the variable **anotherStudent**, member by member.

In contrast, aggregate arithmetic operations and comparisons are not supported (primarily because they wouldn’t make sense): `student = student * anotherStudent; // Not allowed` `if (student < anotherStudent) // Not allowed`

Furthermore, aggregate I/O is not supported: `cin >> student; // Not allowed`

We must input or output a **struct** variable one member at a time:

```
cin >> student.firstName;
cin >> student.lastName;
...
```

According to the table, an entire **struct** can be passed as an argument, as we did in the previous example. The **struct** variable **student** was passed as a value parameter because we did not change any field. Had we needed to do so, we would have passed it as a reference parameter. A **struct** can also be returned as the value of a value-returning function.

Let’s define another function that takes a **StudentRec** variable as a parameter. The task of this function is to determine if a student’s grade in a course is consistent with his or her overall grade-point average (GPA). We define **consistent** to mean that the course grade corresponds correctly to the rounded GPA. The GPA is calculated on a four-point scale, where A is 4, B is 3, C is 2, D is 1, and F is 0. If the rounded GPA is 4 and the course grade is A, then the function returns **true**. If the rounded GPA is 4 and the course grade is not A, then the function returns **false**. Each of the other grades is tested in the same way.

The **Consistent** function is coded below. The parameter **aStudent**, a **struct** variable of type **StudentRec**, is passed by value.

```
bool Consistent(StudentRec aStudent)
// Returns true if the course grade is consistent
// with the overall GPA; false, otherwise
{
    int roundedGPA = int(aStudent.gpa + 0.5);

    switch (roundedGPA)
    {
    case 0: return (aStudent.courseGrade == F);
    case 1: return (aStudent.courseGrade == D);
    case 2: return (aStudent.courseGrade == C);
    case 3: return (aStudent.courseGrade == B);
    case 4: return (aStudent.courseGrade == A);
    }
}
```

## More About Struct Declarations

To complete our initial look at C++ structs, we give a more complete syntax template for a **struct** type declaration:

### StructDeclaration

![](img/bd41361c8cd4e736eeb035c1237fbe0f_654_0.png)

As you can see in the syntax template, two items are optional: TypeName (the name of the **struct** type being declared) and VariableList (a list of variable names between the right brace and the semicolon). Our examples thus far have declared a type name but have not included a variable list. The variable list allows you not only to declare a **struct** type, but also to declare variables of that type, all in one statement. For example, you could write the declarations `struct StudentRec { string firstName; string lastName; ... };`

```
struct StudentRec
{
    string firstName;
    string lastName;
    ...
};
StudentRec firstStudent;
StudentRec student;
```
