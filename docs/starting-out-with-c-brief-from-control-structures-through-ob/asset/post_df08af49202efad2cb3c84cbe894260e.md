
- 37. A destructor has the same name as the class, but is preceded by a(n) ______ character.
- 38. Like constructors, destructors cannot have a(n) ______ type.
- 39. A constructor whose arguments all have default values is a(n) ______ constructor.
- 40. A class may have more than one constructor, as long as each has a different ______.
- 41. A class may only have one default ______ and one ______.
- 42. A(n) ______ may be used to pass arguments to the constructors of elements in an object array.

## Algorithm Workbench

- 43. Write a class declaration named Circle with a private member variable named radius. Write set and get functions to access the radius variable, and a function named getArea that returns the area of the circle. The area is calculated as
- 44. Add a default constructor to the Circle class in question 43. The constructor should initialize the radius member to 0.
- 45. Add an overloaded constructor to the Circle class in question 44. The constructor should accept an argument and assign its value to the radius member variable.
- 46. Write a statement that defines an array of five objects of the Circle class in question 45. Let the default constructor execute for each element of the array.
- 47. Write a statement that defines an array of five objects of the Circle class in question 45. Pass the following arguments to the elements’ constructors: 12, 7, 9, 14, and 8.
- 48. Write a for loop that displays the radius and area of the circles represented by the array you defined in question 47.

```
3.14159 * radius * radius
```

| Animal | Medication | Nurse |
| :--- | :--- | :--- |
| Inoculate | Operate | Advertise |
| Doctor | Invoice | Measure |
| Patient | Client | Customer |

- 50. Look at the following description of a problem domain:
The bank offers the following types of accounts to its customers: savings accounts, checking accounts, and money market accounts. Customers are allowed to deposit money into an account (thereby increasing its balance), withdraw money from an account (thereby decreasing its balance), and earn interest on the account. Each account has an interest rate.
Assume that you are writing an application that will calculate the amount of interest earned for a bank account.
- A) Identify the potential classes in this problem domain.
- B) Refine the list to include only the necessary class or classes for this problem.
- C) Identify the responsibilities of the class or classes.

## True or False

- 51. T F Private members must be declared before public members.
- 52. T F Class members are private by default.
- 53. T F Members of a struct are private by default.
- 54. T F Classes and structures in C++ are very similar.
- 55. T F All private members of a class must be declared together.
- 56. T F All public members of a class must be declared together.
- 57. T F It is legal to define a pointer to a class object.
- 58. T F You can use the new operator to dynamically allocate an instance of a class.
- 59. T F A private member function may be called from a statement outside the class, as long as the statement is in the same program as the class declaration.
- 60. T F Constructors do not have to have the same name as the class.
- 61. T F Constructors may not have a return type.
- 62. T F Constructors cannot take arguments.
- 63. T F Destructors cannot take arguments.
- 64. T F Destructors may return a value.
- 65. T F Constructors may have default arguments.
- 66. T F Member functions may be overloaded.
- 67. T F Constructors may not be overloaded.
- 68. T F A class may not have a constructor with no parameter list, and a constructor whose arguments all have default values.
- 69. T F A class may only have one destructor.
- 70. T F When an array of objects is defined, the constructor is only called for the first element.
- 71. T F To find the classes needed for an object-oriented application, you identify all of the verbs in a description of the problem domain.
- 72. T F A class's responsibilities are the things the class is responsible for knowing, and actions the class must perform.

## Find the Errors

Each of the following class declarations or programs contain errors. Find as many as possible.

```
73. class Circle:
{
private
    double centerX;
    double centerY;
    double radius;
public
    setCenter(double, double);
    setRadius(double);
}
```

```
74. #include <iostream>
using namespace std;
Class Moon;
{
Private:
double earthWeight;
double moonWeight;
Public:
Moon(double ew);
{
earthWeight = ew; moonWeight = earthWeight / 6; }
double getMoonWeight();
{ return moonWeight; }
}
int main()
{
double earth;
cout >> "What is your weight? ";
cin << earth;
Moon lunar(earth);
cout << "On the moon you would weigh "
<< "lunar.getMoonWeight() << endl;
return 0;
}
```

```
75. #include <iostream>
using namespace std;
class DumbBell;
{
int weight;
public:
void setWeight(int);
};
void setWeight(int w)
{
weight = w;
}
int main()
{
DumbBell bar;
DumbBell(200);
cout << "The weight is " << bar.weight << endl;
return 0;
}
```

```
76. class Change
{
public:
int pennies;
int nickels;
int dimes;
int quarters;
Change()
{ pennies = nickels = dimes = quarters = 0; }
Change(int p = 100, int n = 50, d = 50, q = 25);
};

void Change::Change(int p, int n, d, q)
{
    pennies = p;
    nickels = n;
    dimes = d;
    quarters = q;
}
```

## Programming Challenges

### 1. Date

Design a class called Date. The class should store a date in three integers: month, day, and year. There should be member functions to print the date in the following forms:

- 12/25/10
- December 25, 2010
- 25 December 2010

Demonstrate the class by writing a complete program implementing it.

Input Validation: Do not accept values for the day greater than 31 or less than 1. Do not accept values for the month greater than 12 or less than 1.

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_817_0.png)

### 2. Employee Class

Write a class named Employee that has the following member variables:

- name. A string that holds the employee's name.
- idNumber. An int variable that holds the employee's ID number.
- department. A string that holds the name of the department where the employee works.
- position. A string that holds the employee's job title.

The class should have the following constructors:

- A constructor that accepts the following values as arguments and assigns them to the appropriate member variables: employee's name, employee's ID number, department, and position.
- A constructor that accepts the following values as arguments and assigns them to the appropriate member variables: employee's name and ID number. The department and position fields should be assigned an empty string ("").
- A default constructor that assigns empty strings ("") to the name, department, and position member variables, and 0 to the idNumber member variable.

Write appropriate mutator functions that store values in these member variables and accessor functions that return the values in these member variables. Once you have written the class, write a separate program that creates three Employee objects to hold the following data.

| Name | ID Number | Department | Position |
|---|---|---|---|
| Susan Meyers | 47899 | Accounting | Vice President |
| Mark Jones | 39119 | IT | Programmer |
| Joy Rogers | 81774 | Manufacturing | Engineer |

The program should store this data in the three objects and then display the data for each employee on the screen.

### 3. car Class

Write a class named car that has the following member variables:

- **yearModel**. An int that holds the car's year model.
- **make**. A string that holds the make of the car.
- **speed**. An int that holds the car's current speed.

In addition, the class should have the following constructor and other member functions.

- **Constructor**. The constructor should accept the car's year model and make as arguments. These values should be assigned to the object's yearModel and make member variables. The constructor should also assign 0 to the speed member variable.
- **Accessor**. Appropriate accessor functions to get the values stored in an object's yearModel, make, and speed member variables.
- **accelerate**. The accelerate function should add 5 to the speed member variable each time it is called.
- **brake**. The brake function should subtract 5 from the speed member variable each time it is called.

Demonstrate the class in a program that creates a car object, and then calls the accelerate function five times. After each call to the accelerate function, get the current speed of the car and display it. Then, call the brake function five times. After each call to the brake function, get the current speed of the car and display it.

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_818_0.png)

### 4. Personal Information Class

Design a class that holds the following personal data: name, address, age, and phone number. Write appropriate accessor and mutator functions. Demonstrate the class by writing a program that creates three instances of it. One instance should hold your information, and the other two should hold your friends' or family members' information.

### 5. RetailItem Class

Write a class named RetailItem that holds data about an item in a retail store. The class should have the following member variables:

- **description**. A string that holds a brief description of the item.
- **unitsOnHand**. An int that holds the number of units currently in inventory.
- **price**. A double that holds the item's retail price.

Write a constructor that accepts arguments for each member variable, appropriate mutator functions that store values in these member variables, and accessor functions that return the values in these member variables. Once you have written the class,
