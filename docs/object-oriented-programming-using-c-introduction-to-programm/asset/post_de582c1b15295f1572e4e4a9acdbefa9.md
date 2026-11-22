

## TWO TRUTHS AND A LIE: DISADVANTAGES OF USING MULTIPLE INHERITANCE

- 1. Programmers are in general agreement that multiple inheritance is one of the most important benefits of object-oriented programming.
- 2. Multiple inheritance is never required to solve a programming problem; the same results always can be achieved through single inheritance.
- 3. A derived class with more than one parent must provide for the constructors of all parents.

## USING VIRTUAL BASE CLASSES

You already know that a base class may have many descendants through single inheritance. A college might use a Person base class, for example, and create child classes Student, Employee, and Alumnus. You also know that a class may inherit from two other classes through multiple inheritance. For example, a StudentEmployee class might inherit from both Student and Employee, as StudentEmployee objects might take advantage of already developed functions in each of its parent classes. The class definition for StudentEmployee would begin as follows:

```
class StudentEmployee : public Student, public Employee
```

Figure 10-29 shows the relationship that occurs when StudentEmployee inherits from both Student and Employee, and both Student and Employee inherit from Person. The StudentEmployee class ends up being a descendant of Person two times; without intervention, StudentEmployee would end up with two copies of each member of Person.

![](img/931ae0131a3043a96531f0f62c6ccd8c_505_0.png)

Figure 10-29 Diagram of the family tree of the StudentEmployee class

To avoid this duplicate inheritance, you use the keyword virtual when you define each of the child classes. The word virtual indicates that the base class should be used only once. The headers of the classes become:

```
class Student : virtual public Person
```

and

```
class Employee : virtual public Person
```

Now when StudentEmployee is defined as follows, the members of Person are included just once in StudentEmployee:

```
class StudentEmployee: public Student, public Employee
```

Alternately, you could define StudentEmployee using the keyword virtual in its class definition, as follows:

```
class StudentEmployee: virtual public Student, virtual public Employee
```

By adding virtual to the StudentEmployee inheritance definition, you forestall problems when new classes are created based on StudentEmployee and another of the classes in its family tree.

Handling the constructor functions when a class is derived from two classes with a common ancestor can be complicated. When a StudentEmployee object is constructed, it needs to construct its base classes. If its base classes, Student and Employee, both are constructed as usual (without using the keyword virtual), then Person would be constructed twice.

When you write the StudentEmployee class constructor, it must handle the construction needs of Student, Employee, and Person. For example, if the Person constructor requires values for ID number and name, the Student constructor requires a grade point average, the Employee constructor requires an hourly rate, and the StudentEmployee constructor requires a limit on the number of hours allowed to work per week, then the StudentEmployee constructor might take the following form:

```
StudentEmployee (int idNum, string name, double gradePoint,
double hourlyRate, int workHoursLimit);
StudentEmployee (workHoursLimit, Person(idNum, name),
Student(gradePoint), Employee(hourlyRate) { };
```

If the Student and Employee classes did not use the word virtual, each would construct a Person. Because the virtual keyword is used when Student and Employee inherit from Person, the construction of Student and Employee does not prompt the construction of Person. Instead, StudentEmployee must construct all of its ancestors; that is, StudentEmployee must construct Person, Student, and Employee.

> A derived class can have both virtual and nonvirtual base classes.

> Many of the constructor complications that occur when inheriting from multiple classes are minimized if you always include a default constructor for every class.

## TWO TRUTHS AND A LIE: USING VIRTUAL BASE CLASSES

- 1. You use the keyword virtual when you define child classes to avoid duplicate inheritance.
- 2. The word virtual indicates that the base class should be used only once even though it appears more than once in a class's ancestry.
- 3. When you write a child class constructor, it must supply arguments for all its parents' constructors.

## YOU DO IT

## CREATING A BASE CLASS

In the next sets of steps, you create two classes: Car and Convertible. The Car class serves as a base class and includes features common to all cars—an ignition that is off or on, and a current speed. The Convertible class extends the Car class so that a Convertible possesses the added feature of a top that lowers and raises. These steps create and test the Car class.

- 1. Open a new file in your C++ editor, and type the statements you need to create the Car class.

```
#include<iostream>
using namespace std;
```

- 2. The Car class contains two fields. One is a bool flag indicating whether the ignition is on; the other holds the Car's current speed in miles per hour. There are four member functions: two functions that turn the ignition on and off, a function that sets the Car's speed, and a function that displays a Car's status. (If your compiler does not support type bool, you can use int as the type for isIgnitionOn, setting it to 0 when the ignition is off, and 1 when it is on.)

```
class Car
{
private:
    bool isIgnitionOn;
    int speed;
public:
    void turnIgnitionOn();
    void turnIgnitionOff();
    void setSpeed(int);
    void showCar();
};
```

To keep this example short, the Car class contains no constructor. However, in a fully functional class you might consider instantiating every Car object with the ignition off and a speed of 0.

- 3. The function that displays the values of a Car's fields uses the value of the isIgnitionOn flag to determine whether the Car is running. It also displays the current speed of the Car.

```
void Car::showCar()
{
    if(isIgnitionOn)
        cout << "Ignition is on. ";
    else
        cout << "Ignition is off. ";
    cout << "Speed is " << speed << endl;
}
```

- 4. The two functions named turnIgnitionOn() and turnIgnitionOff() are similar; each sets the value of the isIgnitionOn flag, making it true or false. Additionally, when you turn the ignition off, it makes sense to set the Car's speed to 0.

```
void Car::turnIgnitionOn()
{
    isIgnitionOn = true;
}
void Car::turnIgnitionOff()
{
    speed = 0;
    isIgnitionOn = false;
}
```

- 5. The setSpeed() function takes an integer argument and uses it to set the value of the speed field. However, no Car is allowed a speed greater than 65 miles per hour; and no Car is allowed any speed other than 0 if the ignition is off.

```
void Car::setSpeed(int mph)
{
    const int STD_LIMIT = 65;
    if(isIgnitionOn)
        if (mph < STD_LIMIT)
            speed = mph;
        else
            speed = STD_LIMIT;
    else
        cout << "Can't set speed - ignition is off!" <<
        endl;
}
```

> When developing a class, you might consider rejecting unacceptable values as well as those over the standard legal speed limit.

- 6. Add a main() function that demonstrates the class functions at work. The main() function declares a Car object, turns the Car on and sets a speed, shows the Car values, and so on.

```
int main()
{
    Car myCar;
    myCar.turnIgnitionOn();
    myCar.setSpeed(35);
    myCar.showCar();
    myCar.setSpeed(70);
    myCar.showCar();
    myCar.turnIgnitionOff();
    myCar.showCar();
    return 0;
}
```

- 7. Save the file as Car.cpp. Compile and run the program. The output appears in Figure 10-30. Notice that even though the main() function attempts to set the Car's speed at 70 miles per hour at one point, the setSpeed() function enforces a limit of 65 miles per hour.

![](img/931ae0131a3043a96531f0f62c6ccd8c_509_0.png)

Figure 10-30 Output of Car.cpp program

## CREATING A CHILD CLASS

The Car class doesn't contain anything unusual; you have already created many classes like it. You could create a similar class from scratch to use for a Convertible, but it is more convenient to create a child class derived from Car. You create the Convertible class and a demonstration program in the next set of steps.

- 1. Remove the entire main() function from the Car.cpp file, and save the abbreviated file as Convertible.cpp. You will create the Convertible class within this new file.

As an alternative to creating the Convertible class in the same file as the Car class, you could save the Car class in a file by itself and include it (by using a #include statement) in a new file named Convertible.cpp.

- 2. At the bottom of the file, after the existing Car class code, define the Convertible class as an extension of the Car class. The Convertible class contains one new data member named isTopUp that holds the status of the Convertible's top. Three functions work with this data field: one puts the top up, another puts it down, and the third displays the Convertible's status, including the state of its top.

