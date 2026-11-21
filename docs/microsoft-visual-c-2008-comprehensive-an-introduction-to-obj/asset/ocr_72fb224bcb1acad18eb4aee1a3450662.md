# YOU DO IT

# CREATING A CLASS AND OBJECTS

In this section, you will create a Student class and instantiate objects from it. This class contains an ID number, last name, and grade point average for the Student. It also contains properties that get and set each of these fields. You will also pass each Student object to a method.

To create a Student class:

+   1. Open a new file in your text editor. Begin the Student class by declaring the class name, inserting an opening curly brace, and declaring three private fields that will hold an ID number, last name, and grade point average, as follows:

```
class Student
{
    private int idNumber;
    private string lastName;
    private double gradePointAverage;
}
```

+   2. Add two constants that represent the highest and lowest possible values for a grade point average.

```
public const double HIGHEST_GPA = 4.0;
public const double LOWEST_GPA = 0.0;
```

+   3. Add two properties that get and set idNumber and lastName. By convention, properties have an identifier that is the same as the field they service, except they start with a capital letter.

```
public int IdNumber
{
    get
    {
        return idNumber;
    }
    set
    {
        idNumber = value;
    }
}
public string LastName
{
    get
    {
        return LastName;
    }
    set
    {
        lastName = value;
    }
}
```