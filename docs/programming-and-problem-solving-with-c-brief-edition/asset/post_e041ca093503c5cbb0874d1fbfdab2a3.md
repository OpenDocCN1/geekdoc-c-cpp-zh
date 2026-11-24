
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
```

According to the table, an entire struct can be passed as an argument, as we did in the previous example. The struct variable student was passed as a value parameter because we did not change any field. Had we needed to do so, we would have passed it as a reference parameter. A struct can also be returned as the value of a value-returning function.

Let's define another function that takes a StudentRec variable as a parameter. The task of this function is to determine if a student's grade in a course is consistent with his or her overall grade-point average (GPA). We define consistent to mean that the course grade corresponds correctly to the rounded GPA. The GPA is calculated on a four-point scale, where A is 4, B is 3, C is 2, D is 1, and F is 0. If the rounded GPA is 4 and the course grade is A, then the function returns true. If the rounded GPA is 4 and the course grade is not A, then the function returns false. Each of the other grades is tested in the same way.

The Consistent function is coded below. The parameter aStudent, a struct variable of type StudentRec, is passed by value.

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

To complete our initial look at C++ structs, we give a more complete syntax template for a struct type declaration:

![](img/2f70687b46b1c97cd2f65c31b526af4b_514_0.png)

As you can see in the syntax template, two items are optional: TypeName (the name of the struct type being declared) and VariableList (a list of variable names between the right brace and the semicolon). Our examples thus far have declared a type name but have not included a variable list. The variable list allows you not only to declare a struct type, but also to declare variables of that type, all in one statement. For example, you could write the declarations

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

In this book, we avoid combining variable declarations with type declarations, preferring to keep the two notions separate.

If you omit the type name but include the variable list, you create an anonymous type:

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
| :--- | :--- |
| Open files for processing | |
| IF file not opened okay | |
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

### PrepareFile(In/out: text)

```
Prompt for file name
Read file name
Open file
If file not opened okay
Write error message
Return 1
Return
```

The next module is where the counters get incremented. The counters should be bound together in a record (Counters) and the record should be passed as a parameter to the module, along with the character.

### IncrementCounters(In/out: counters, In: character) Level 1

```
IF (isupper(character))
Increment uppercaseCounter
ELSE IF (islower(character))
Increment lowercaseCounter
ELSE IF (isdigit(character))
Increment digitCounter
SWITCH (character)
Case ':' : Increment blankCounter
Case ';' :
Case '.' :
Case '?' : Increment punctuationCounter
```

The last module calculates and prints the percentages. Because the output goes to the standard input device, only the record containing the counters is passed as a parameter.

### Calculate and Print Percentages(In: counters)

```
Set Total to sum of 6 counters
Print "Percentage of uppercase letters: ", uppercaseCounter / Total * 100
Print "Percentage of lowercase letters: ", lowercaseCounter / Total * 100
Print "Percentage of decimal digits: ", digitCounter / Total * 100
Print "Percentage of blanks: ", blankCounter / Total * 100
Print "Percentage of end-of-sentence punctuation: ", punctuationCounter / Total * 100
```

Coding these modules is very straightforward. We show the declaration of the record and the function prototypes here and leave the rest of the coding as an exercise. Note that because the counters are encapsulated into a record named Counters, we remove the word “Counter” from the variable names. Also, we need to add one more module: Initialize Counters. This initialization could be done within main, but creating a separate function to handle this task would be better style.

```
struct Counters
{
    int uppercase; // Number of uppercase letters
    int lowercase; // Number of lowercase letters
    int blank; // Number of blanks
    int digit; // Number of digits
    int punctuation; // Number of end ‘.’, ‘?’, ‘!’
    int allElse; // Remaining characters
};

void PrepareFile(ifstream& text);
// This function reads in a file name and opens the file.
// If the file is not found, an error code is returned

void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate character counter

void InitializeCounters(Counters& counters);
// This function initializes the counter fields to zero

void CalculateAndPrint(Counters counters);
// This function prints the percentage of the total each
// of character category
```

- 10.4.1 Can an anonymous user-defined type be a parameter in a function? (p. 490)
- 10.4.2 What is contained between the braces of a struct definition? (p. 484)
- 10.4.3 Which operator is used as the member selector of a struct? (p. 486)
- 10.4.4 When is memory allocated to a C++ struct? (p. 484)

## 10.5 Hierarchical Records

> Hierarchical record A record in which at least one of the components is itself a record.

We have seen examples in which the components of a record are simple variables and strings. A component of a record can also be another record. Records whose components are themselves records are called hierarchical records.

Let's look at an example in which a hierarchical structure is appropriate. Suppose a small machine shop keeps information about each of its machines. These data include descriptive information, such as the identification number, a description of the machine, the purchase date, and the cost. They also include statistical information, such as the number of down days, the failure rate, and the date of last service. What is a reasonable way of representing all this information? First, let's look at a flat (nonhierarchical) record structure that holds this information.
