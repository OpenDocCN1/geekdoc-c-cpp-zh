
![](img/072322c3be4443731901ac3fb2a79d1a_507_0.png)

## Accessing Individual Components

Member selector The expression used to access components of a struct variable. It is formed by using the struct variable name and the member name, separated by a dot (period).

To access an individual member of a struct variable, you give the name of the variable, followed by a dot (period), and then the member name. This expression is called a member selector. The syntax template is

```
MemberSelector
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

The component of a struct accessed by the member selector is treated just like any other variable on the same type. It may be used in an assignment statement, passed as an argument, and so on. FIGURE 10.5 shows the struct variable student, along with the member selector for each member. In this example, we assume that some processing has already taken place, so values are stored in some of the components.

Let's demonstrate the use of these member selectors. Using our student variable, the following function takes in a student record as a parameter, adds up the program grade, the quiz grade, and the final exam grade; and returns a letter grade as the result:

```
GradeType CalculateGrade(StudentRecord aStudent)
{
 int grade = student.finalExam + student.programGrade +
 student.quizGrade;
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

![](img/072322c3be4443731901ac3fb2a79d1a_508_0.png)

## Aggregate Operations on Structs

In addition to accessing individual components of a struct variable, we can in some cases use aggregate operations. An aggregate operation is one that manipulates the struct as an entire unit.
The following table summarizes the aggregate operations that C++ supports for struct variables:

> Aggregate operation - An operation on a data structure as a whole, as opposed to an operation on an individual component of the data structure.

| Aggregate Operation | Supported for Structs? |
|---|---|
| I/O | No |
| Assignment | Yes |
| Arithmetic | No |
| Comparison | No |
| Argument passage | Yes, by value or by reference |
| Return as a function's return value | Yes |

According to the table, one struct variable can be assigned to another. To do so, however, both variables must be declared to be of the same type. For example, given the declarations

```
StudentRec student;
StudentRec anotherStudent;
```

the statement

```
anotherStudent = student;
```

copies the entire contents of the struct variable student to the variable anotherStudent, member by member.

In contrast, aggregate arithmetic operations and comparisons are not supported (primarily because they wouldn't make sense):

```
student = student * anotherStudent; // Not allowed
if (student < anotherStudent) // Not allowed
```

Furthermore, aggregate I/O is not supported:

```
cin >> student; // Not allowed
```

We must input or output a struct variable one member at a time:

```
cin >> student.firstName;
cin >> student.lastName;
...
```

According to the table, an entire struct can be passed as an argument, as we did in the previous example. The struct variable student was passed as a value parameter because we did not change any field. Had we needed to do so, we would have passed it as a reference parameter. A struct can also be returned as the value of a value-returning function.

Let's define another function that takes a StudentRec variable as a parameter. The task of this function is to determine if a student's grade in a course is consistent with his or her overall grade-point average (GPA). We define consistent to mean that the course grade corresponds correctly to the rounded GPA. The GPA is calculated on a four-point scale, where A is 4, B is 3, C is 2, D is 1, and F is 0. If the rounded GPA is 4 and the course grade is A, then the function returns true. If the rounded GPA is a 4 and the course grade is not A, then the function returns false. Each of the other grades is tested in the same way.

The consistent function is coded below. The parameter aStudent, a struct variable of type StudentRec, is passed by value.

![](img/072322c3be4443731901ac3fb2a79d1a_509_0.png)

```
case 1: return (aStudent.courseGrade == D);
case 2: return (aStudent.courseGrade == C);
case 3: return (aStudent.courseGrade == B);
case 4: return (aStudent.courseGrade == A);
}
```

## More About Struct Declarations

To complete our initial look at C++ structs, we give a more complete syntax template for
a struct type declaration:

### StructDeclaration

![](img/072322c3be4443731901ac3fb2a79d1a_510_0.png)

As you can see in the syntax template, two items are optional: TypeName (the name of the
struct type being declared) and VariableList (a list of variable names between the right
brace and the semicolon). Our examples thus far have declared a type name but have not
included a variable list. The variable list allows you not only to declare a struct type, but
also to declare variables of that type, all in one statement. For example, you could write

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

more compactly in the form

```
struct StudentRec
{
    string firstName;
    string lastName;
    ...
} firstStudent, student;
```

In this book, we avoid combining variable declarations with type declarations, preferring
to keep the two notions separate.

If you omit the type name but include the variable list, you create an anonymous
type:

```
struct
{
    int firstMember;
    float secondMember;
} someVar;
```

Here, someVar is a variable of an anonymous type. No other variables of that type can be declared because the type has no name. Therefore, someVar cannot participate in aggregate operations such as assignment or argument passage. The cautions given previously against anonymous typing of enumeration types apply to struct types as well.

## Binding Like Items

When data are obviously related, they should be collected into a record. For example, a name is made up of a first name, a middle name (or initial), and a last name. Rather than keeping these three values as separate variables, they should be bound into a record.

```
struct Name
{
string firstName;
string middleName;
string lastName;
};
```

In the billing program for a lawn care service in Chapter 8, input and output files were passed to each module. It would be easier to bind these files into a record and pass them as one variable rather than two.

```
struct Files
{
istream inFile;
ostream outFile;
};
```

## SOFTWARE MAINTENANCE CASE STUDY: Changing a Loop Implementation

MAINTENANCE TASK: Remember the Rich Uncle case study in Chapter 7? This problem counted the number of times certain characters were used in a text file. Now that we know how to implement modules as functions, let's rewrite the program. Rather than looking at the code, we go back to the top-down design.

| Main | Level 0 |
|---|---|
| Open files for processing | |
| If file not error okay | |
| Write error message | |
| Return 1 | |
| Get a character | |
| DO | |
| Process character | |
| Get a character | |
| WHILE (more data) | |
| Print table | |
| Close files | |

Let's incorporate the file processing within a separate module, which takes the name of the file as a parameter.

```
PrepareFile (In/out: text)
Prompt for file name
Read file name
Open file
If file not opened okay
Write error message
Return 1
Return
```

The next module is where the counters get incremented. The counters should be bound together in a record (counters) and the record should be passed as a parameter to the module, along with the character.

```
IncrementCounters(In/out: counters, In: character) Level 1
IF (isupper(character))
Increment uppercaseCounter
ELSE IF (islower(character))
Increment lowercaseCounter
ELSE IF (isdigit(character))
Increment digitCounter
SWITCH (character)
Case ' ' : Increment blankCounter
Case '.' :
Case '?' : Increment punctuationCounter
```

The last module calculates and prints the percentages. Because the output goes to the standard input device, only the record containing the counters is passed as a parameter.

```
Calculate and Print Percentages(In: counters)
Set Total to sum of 6 counters
Print "Percentage of uppercase letters:"; uppercaseCounter / Total * 100
Print "Percentage of lowercase letters:"; lowercaseCounter / Total * 100
Print "Percentage of decimal digits:"; digitCounter / Total * 100
Print "Percentage of blanks:"; blankCounter / Total * 100
Print "Percentage of end-of-sentence punctuation:"; punctuationCounter / Total * 100
```
