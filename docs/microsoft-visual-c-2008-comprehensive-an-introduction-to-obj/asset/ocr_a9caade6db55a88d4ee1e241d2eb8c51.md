```
public class Student : IComparable<Student>
{
    public int IdNumber (get; set;)
    public string Name (get; set;)
    public Student(int id, string name)
    {
        IdNumber = id;
        Name = name;
    }
    public override string ToString()
    {
        return("Student #" + IdNumber + " " + Name);
    }
    public int CompareTo(Student stu)
    {
        int returnVal;
        if(IdNumber == stu.IdNumber)
            returnVal = 0;
        else
        {
            if(IdNumber > stu.IdNumber)
                returnVal = 1;
            else
                returnVal = -1;
        }
        return returnVal;
    }
}
```

Figure 20-18 The Student class with a CompareTo() method

The generic method that can compare objects using the CompareTo() method instead of the greater-than sign can be written as shown in Figure 20-19. In the shaded sections, the greater-than comparisons have been replaced by CompareTo() method calls. However, the method in Figure 20-19 is still not complete.

```
public static T FindLargest<T>(T val1, T val2, T val3)
{
    T largest;
    if(val1.CompareTo(val2) > 0)
        largest = val1;
    else
        largest = val2;
    if(val3.CompareTo(largest) > 0)
        largest = val3;
    return largest;
}
```

> >>DON'T DO IT.
> This generic method does not work because it is not constrained yet.

Figure 20-19 FindLargest() method that uses the CompareTo() method