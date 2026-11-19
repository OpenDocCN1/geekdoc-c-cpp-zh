# 11.34 Why does the following class need a destructor? Add one.

```
class Person
{
public:
    Person()
    {
        numberOfChildren = 0;
        children = new string[20];
    }

    void addAChild(string name)
    {
        children[numberOfChildren++] = name;
    }

    string* getChildren()
    {
        return children;
    }

    int getNumberOfChildren()
    {
        return numberOfChildren;
    }

private:
    string* children;
    int numberOfChildren;
};
```

# 11.13 Case Study: The Course Class

This section designs a class for modeling courses.

Suppose you need to process course information. Each course has a name and a number of students who take the course. You should be able to add/drop a student to/from the course. You can use a class to model the courses, as shown in Figure 11.5.

| Member | Description |
| :--- | :--- |
| -courseName: string | The name of the course. |
| -students: string* | An array of students who take the course. students is a pointer for the array. |
| -numberOfStudents: int | The number of students (default: 0). |
| -capacity: int | The maximum number of students allowed for the course. |
| +Course(courseName: string&, capacity: int) | Creates a Course with the specified name and maximum number of students allowed. |
| +Course() | Destructor |
| +getCourseName(): string const | Returns the course name. |
| +addStudent(name: string&): void | Adds a new student to the course. |
| +dropStudent(name: string&): void | Drops a student from the course. |
| +getStudents(): string* const | Returns the array of students for the course. |
| +getNumberOfStudents(): int const | Returns the number of students for the course. |

FIGURE 11.5 The Course class models the courses.