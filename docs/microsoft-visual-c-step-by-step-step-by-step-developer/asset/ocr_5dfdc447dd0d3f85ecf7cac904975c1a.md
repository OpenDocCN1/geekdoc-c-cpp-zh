If you feel this syntax is a little too concise, you can name each parameter provided to the constructor:
var grade1 = new Grade(StudentID:1, Subject:"Math", SubjectGrade:'A');

The real joy of records comes when you discover that they have a built-in implementation of the ToString method that displays the contents of the record automatically. The following statements:

```
Console.WriteLine(grade1);
Console.WriteLine(grade2);
Console.WriteLine(grade3);
```

display the output shown here:
Grade { StudentID = 1, Subject = Math, SubjectGrade = A }
Grade { StudentID = 1, Subject = French, SubjectGrade = C }
Grade { StudentID = 1, Subject = Math, SubjectGrade = A }

Additionally, a record type overrides the equality operator, ==, enabling you to write code such as the following statement, which displays the value True:
Console.WriteLine($"grade1 == grade3");

> Note Chapter 22, "Operator overloading," describes how to overload operators in your own types.

Another trick provided by records is the ability to partially copy data from one record to another. If you wanted to create another Grade record with an A for Math but for a different student, you could use the following code:
var grade4 = grade1 with { StudentID = 2 };

Record types support deconstruction to enable you to quickly retrieve the field values from a record. You create a tuple with variables to match each of the fields, and then assign the record to the tuple. The compiler can infer the type of each variable in the tuple automatically. In the Grade example, you can deconstruct a record and display the field values using a tuple like this:
var (studentID, subjectName, grade) = grade1;
Console.WriteLine($"({studentID}, {subjectName}, {grade})");

In the final exercise in this chapter, you'll create a record type that captures student enrollment information when they sign up for a class in school.

# To define and use a record type

+   1. In Visual Studio 2022, open the StudentEnrollment solution, which is located in the \\Microsoft Press\\VCSBS\\Chapter 15\\StudentEnrollment folder in your Documents folder. This project contains the Program.cs file, with the Main and doWork test harness methods that you've seen before.

+   2. In Solution Explorer, right-click the StudentEnrollment project, point to Add, and then select Class to open the Add New Item – StudentEnrollment dialog.