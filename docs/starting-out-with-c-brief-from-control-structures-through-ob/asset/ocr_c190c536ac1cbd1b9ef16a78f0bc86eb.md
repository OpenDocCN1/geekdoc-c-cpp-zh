```
public:
Table(int n) : Furniture(numSeats)
{
 numSeats = n;
}
-Table();
};
```

```
57. class Tank : public Cylinder
{
 private:
 int fuelType;
 double gallons;
 public:
 Tank();
 ~Tank();
 void setContents(double);
 void setContents(double);
 };
```

```
58. class Three : public Two : public One
{
 protected:
 int x;
 public:
 Three(int a, int b, int c), Two(b), Three(c)
 {
 x = a; }
 -Three();
 };
```

![](bbox=[0.08, 0.525, 0.19, 0.67])

# Programming Challenges

+   1. Employee and ProductionWorker Classes

Design a class named Employee. The class should keep the following information in member variables:

+   • Employee name
+   • Employee number
+   • Hire date

Write one or more constructors and the appropriate accessor and mutator functions
for the class.

Next, write a class named ProductionWorker that is derived from the Employee
class. The ProductionWorker class should have member variables to hold the follow-
ing information:

+   • Shift (an integer)
+   • Hourly pay rate (a double)

The workday is divided into two shifts: day and night. The shift variable will hold an
integer value representing the shift that the employee works. The day shift is shift 1
and the night shift is shift 2. Write one or more constructors and the appropriate
accessor and mutator functions for the class. Demonstrate the classes by writing a
program that uses a ProductionWorker object.