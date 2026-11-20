
```java
public class SubClassSuperClassMethods
{
   public static void main(String[] args)
   {
      Rectangle myRectangle1 = new Rectangle();
      Rectangle myRectangle2 = new Rectangle(8, 6);

      Box myBox1 = new Box();
      Box myBox2 = new Box(10, 7, 3);

      System.out.println("Line 9: myRectangle1: " +
                         + myRectangle1);
      System.out.print("Line 10: Area of myRectangle1: "
                       + myRectangle1.area());
      System.out.println("Line 11: myRectangle2: "
                         + myRectangle2);
      System.out.print("Line 12: Area of myRectangle2: "
                       + myRectangle2.area());
      System.out.println("Line 13: myBox1: " + myBox1);
      System.out.print("Line 14: Surface Area of myBox1: "
                       + myBox1.area());
      System.out.println("Line 15: Volume of myBox1: "
                         + myBox1.volume());
      System.out.println("Line 16: myBox2: " + myBox2);
      System.out.print("Line 17: Surface Area of myBox2: "
                       + myBox2.area());
      System.out.println("Line 18: Volume of myBox2: "
                         + myBox2.volume());
   }
}
```

## Sample Run

```
Line 9: myRectangle1: Length = 0.0; Width = 0.0
Line 10: Area of myRectangle1: 0.0
Line 11: Area of myRectangle2: 8.0; Width = 6.0
Line 12: Area of myRectangle2: 48.0
Line 13: myBox1: Length = 0.0; Width = 0.0; Height = 0.0
Line 14: Surface Area of myBox1: 0.0
Line 15: Volume of myBox1: 0.0
Line 16: myBox2: Length = 10.0; Width = 7.0; Height = 3.0
Line 17: Surface Area of myBox2: 242.0
Line 18: Volume of myBox2: 210.0
```

The preceding program works as follows: The statement in Line 5 creates the Rectangle object myRectangle1 and initializes its instance variables to 0. The statement in Line 6 creates the Rectangle object myRectangle2 and initializes its instance variables length and width to 8.0 and 6.0, respectively.

The statement in Line 7 creates the `Box` object `myBox1` and initializes its instance variables to 0. The statement in Line 8 creates the `Box` object `myBox2` and initializes its instance variables `length`, `width`, and `height` to 10.0, 7.0, and 3.0, respectively.

The statements in Lines 9 and 10 output the length, width, and area of `myRectangle1`. Because the instance variables of `myRectangle1` are initialized to 0 by the default constructor, the area of the rectangle is 0.0 square units, as shown in the output of Line 10.

The statements in Lines 11 and 12 output the length, width, and area of `myRectangle2`. Because the instance variables `length` and `width` of `myRectangle2` are initialized to 8.0 and 6.0, respectively, by the constructor with parameters, this rectangle's area is 48.0 square units. See the output of Line 12.

The statements in Lines 13, 14, and 15 output the length, width, height, surface area, and volume of `myBox1`. Because the instance variables of `myBox1` are initialized to 0.0 by the default constructor, this box's surface area is 0.0 square units and the volume is 0.0 cubic units. See the output of Lines 14 and 15.

The statements in Lines 16, 17, and 18 output the length, width, height, surface area, and volume of `myBox2`. Because the instance variables `length`, `width`, and `height` of `myBox2` are initialized to 10.0, 7.0, and 3.0, respectively, by the constructor with parameters, this box's surface area is 242.0 square units and the volume is 210.0 cubic units. See the output of Lines 17 and 18.

The output of this program demonstrates that the redefinition of the methods `toString` and `area` in the class `Box` applies only to the objects of type `Box`.

> **NOTE**
> **(Shadowing Variables)** Suppose that the `class SubClass` is derived from the `class SuperClass` and `SuperClass` has a variable named `temp`. You can declare a variable named `temp` in the `class SubClass`. In this case, the variable `temp` of `SubClass` is called a **shadowing variable**. The concept of a shadowing variable is similar to the concept of overriding a method, but it causes confusion. Now the `SubClass` is derived from `SuperClass`, so it inherits the variable `temp` of `SuperClass`. Because a variable named `temp` is already available in `SubClass`, there is seldom if ever any reason to override it. Furthermore, it is poor programming practice to override a variable in the `SubClass`. Anyone reading code with a shadowed variable will have two different declarations of a variable seeming to apply to the shadowed variable of the `SubClass`. This causes confusion and should be avoided. In general, you should avoid shadowing variables.

Next, we give another example illustrating how to create a subclass.

## EXAMPLE 10-3

Suppose that you want to define a class to group the attributes of an employee. There are full-time employees and part-time employees. Part-time employees are paid based on the number of hours worked and an hourly rate. Suppose that you want to define a class to keep track of a part-time employee's information, such as the name, pay rate, and hours worked. You can then print the employee's name, together with his or her wages. Recall that Example 8-8 (Chapter 8) defined the class Person to store the first name and the last name together with the necessary operations on name. Because every employee is a person, we can define a class PartTimeEmployee derived from the class Person. You can also override the method toString of the class Person to print the appropriate information.

The members of the class PartTimeEmployee are as follows:

### Instance Variables

```
private double payRate; //store the pay rate
private double hoursWorked; //store the hours worked
```

### Instance Methods

```
public void setNameRateHours(String first, String last,
double rate, double hours)
//Method to set the first name, last name, payRate,
//and hoursWorked according to the parameters.
//The parameters first and last are passed to the
//superclass.
//Postcondition: firstName = first; lastName = last;
// payRate = rate; hoursWorked = hours;
//
public double getPayRate()
//Method to return the pay rate
//Postcondition: The value of payRate is returned
public double getHoursWorked()
//Method to return the number of hours worked
//Postcondition: The value of hoursWorked is returned
public double calculatePay()
//Method to calculate and return the wages
public String toString()
//Method to return the string consisting of the
//first name, last name, and the wages in the form:
//firstName lastName wages are $$$$.$$
public PartTimeEmployee(String first, String last,
double rate, double hours)
//Constructor with parameters
//Set the first name, last name, payRate, and
//hoursWorked according to the parameters.
//Parameters first and last are passed to the
//superclass.
//Postcondition: firstName = first; lastName = last;
// payRate = rate; hoursWorked = hours;
//
public PartTimeEmployee()
    //Default constructor
    //Set the first name, last name, payRate, and
    //hoursWorked to the default values.
    //The first name and last name are initialized to an empty
    //string by the default constructor of the superclass.
    //Postcondition: firstName = ""; lastName = "";
    //               payRate = 0; hoursWorked = 0;
//
```

Figure 10-5 shows the UML class diagram of the class PartTimeEmployee and the inheritance hierarchy.

![](img/385f0ac1812333f7bf8ea10e955cbe13_691_0.png)

## FIGURE 10-5 UML class diagram of the class PartTimeEmployee and the inheritance hierarchy

The definitions of the member methods of the class PartTimeEmployee are as follows:

```
public String toString()
{
    return (super.toString() + "\\n's wages are: $" + calculatePay());
}
```

```
public double getPayRate()
{
    return payRate;
}
```

```
public double getHoursWorked()
{
    return hoursWorked;
}
```

```
public double calculatePay()
{
    return (payRate * hoursWorked);
}
```

```java
public void setNameRateHours(String first, String last,
                             double rate, double hours)
{
    setName(first, last);
    payRate = rate;
    hoursWorked = hours;
}
```

The definition of the constructor with parameters is as follows. (Note that the body contains a call to the superclass's constructor with parameters.)

```java
public PartTimeEmployee(String first, String last,
                        double rate, double hours)
{
    super(first, last);
    payRate = rate;
    hoursWorked = hours;
}
```

The definition of the default constructor is:

```java
public PartTimeEmployee()
{
    super();
    payRate = 0;
    hoursWorked = 0;
}
```

The definition of the class PartTimeEmployee is:

```java
public class PartTimeEmployee extends Person
{
    private double payRate; //store the pay rate
    private double hoursWorked; //store the hours worked

    //Default constructor
    //Set the first name, last name, payRate, and
    //hoursWorked to the default values.
    //The first name and last name are initialized to an empty
    //string by the default constructor of the superclass.
    //Postcondition: firstName = ""; lastName = "";
    //             payRate = 0; hoursWorked = 0;

    public PartTimeEmployee()
    {
        super();
        payRate = 0;
        hoursWorked = 0;
    }

    //Constructor with parameters
    //Set the first name, last name, payRate, and
    //hoursWorked according to the parameters.
    //Parameters first and last are passed to the
    //superclass.
}
```
