The Employee setFields() function in Figure 10-13 receives values that are intended for fields that are defined in the parent Person class, as well as for fields defined within the Employee class. The Employee::setFields() function could directly assign values to idNum, lastName, and firstName, as shown in Figure 10-14. The shaded lines of code in Figure 10-14 are identical to lines of code in the parent class version of setFields(), so you also can rewrite the Employee class setFields() function to call Person::setFields() function. This version appears in Figure 10-15. You can use either version of Employee::setFields(), the one shown in Figure 10-14 or Figure 10-15, but the one in Figure 10-15 is superior. It requires less work on your part and takes advantage of code reusability. In addition, it makes the parent class responsible for setting its own fields.

```
void Employee::setFields(int num, string last,
   string first, int dep, double sal)
{
   idNum = num;
   lastName = last;
   firstName = first;
   dept = dep;
   hourlyRate = sal;
}
```

Figure 10-14 Workable, but inferior Employee::setFields() function that directly assigns values for parent class fields

```
void Employee::setFields(int num, string last,
   string first, int dep, double sal)
{
   Person::setFields(num, last, first);
   dept = dep;
   hourlyRate = sal;
}
```

Figure 10-15 Improved Employee::setFields() function that calls Person::setFields()

> >>> The version of the Employee::setFields() function in Figure 10-15 provides an additional advantage over the one in Figure 10-14—it could be used even if the data fields in the Person class were declared to be private rather than protected.

In the shaded statement in the setFields() function in Figure 10-15, the values for num, last, and first are passed to the parent class function, where they are assigned to the appropriate fields. It’s important to use the parent class name (Person) and the scope resolution operator when calling setFields(). Without them, the Employee::setFields() function attempts to call itself, which is incorrect.