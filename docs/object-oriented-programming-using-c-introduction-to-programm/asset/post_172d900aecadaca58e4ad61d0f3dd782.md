
## USING MULTIPLE INHERITANCE

A base class may have many derived classes. For example, a company might create an Employee base class, and derive SalariedEmployee, HourlyEmployee, and ContractEmployee classes from it. An InsurancePolicy class might be the basis for AutomobileInsurancePolicy, HomeownersInsurancePolicy, HealthInsurancePolicy, and LifeInsurancePolicy classes. When a child class derives from a single parent, you are using single inheritance.

A child class also can derive from more than one base class; this type of inheritance is called multiple inheritance. For example, suppose you work for a financial services company and have already developed two classes on which you make loans: the classes are named Vehicle and Dwelling. The Vehicle class contains data members such as a vehicle identification number, make, and number of miles the vehicle can travel on a gallon of gas. The Dwelling class contains data members such as number of bedrooms and area in square feet. The two classes are defined in Figures 10-24 and 10-25.

```cpp
class Vehicle
{
    protected:
        int idNumber;
        string make;
        double milesPerGallon;
    public:
        Vehicle(int, string, double);
        void display();
};
Vehicle::Vehicle(int id, string make, double mpg)
{
    idNumber = id;
    this->make = make;
    milesPerGallon = mpg;
}
void Vehicle::display()
{
    cout << "ID #" << idNumber << "  Make: " <<
    make << " gets " << milesPerGallon <<
    " miles per gallon" << endl;
}
```

Figure 10-24 The Vehicle class

```cpp
class Dwelling
{
    protected:
        int numberOfBedrooms;
        int squareFeet;
    public:
        Dwelling(int, int);
        void display();
};
Dwelling::Dwelling(int bedrooms, int sqFeet)
{
    numberOfBedrooms = bedrooms;
    squareFeet = sqFeet;
}
void Dwelling::display()
{
    cout << numberOfBedrooms << " bedrooms and " << squareFeet << " square feet" << endl;
}
```

Figure 10-25 The Dwelling class

Next, suppose, a client applies for a loan on a recreational vehicle—a vehicle that “is a” Vehicle (you drive it; it runs on gas), but also “is a” Dwelling (you sleep, cook, and live in it, at least during road trips). You might choose to create a new class named RV that inherits from both Vehicle and Dwelling. Figure 10-26 shows a simple version of the class.

```cpp
class RV : public Vehicle, public Dwelling
{
    public:
    RV(int, string, double, int, int);
    void display();
};
RV::RV(int id, string make, double mpg, int bedrooms, int sqFt): Vehicle(id, make, mpg),
Dwelling(bedrooms, sqFt)
{
}
void RV::display()
{
    cout << "A recreational vehicle: " << endl;
    Vehicle::display();
    Dwelling::display();
}
```

Figure 10-26 The RV class

The RV class in Figure 10-26 inherits from both Vehicle and Dwelling, so both classes are listed after the colon in the class header, separated by a comma. (The class access specifier for each is public; you could also choose private or protected.) The RV class in Figure 10-26 includes all of the data members of each of its parents’ classes. In this case, the child class contains no new data fields, but it could. The RV class also has access to its parents’ functions, and adds two of its own: a constructor and a display() function.

Five arguments are required in the header for the RV class constructor: three are passed to the Vehicle constructor and the other two are passed to the Dwelling constructor. Additional arguments could have been required and used within the RV constructor. However, in this example, because the RV class declares no new fields of its own, the constructor body is empty.

You can place any statements you like within the RV class display() function. In this case, because the parent classes already contained usable display() functions, those functions are simply called from the child. The scope resolution operators are necessary with the two calls to the parent display() functions, both to distinguish them from the child class function with the same name, and to distinguish them from each other. (If the child class function was not named display(), and only one parent class contained a display() function, then no scope resolution operator would be necessary to use the function.)

Figure 10-27 shows a main() function that creates and displays an RV object, and Figure 10-28 shows the output.

```cpp
int main()
{
   RV aRecreationalVehicle(2345, "Winnebago", 12, 2, 110);
   aRecreationalVehicle.display();
   return 0;
}
```

Figure 10-27 A main() function instantiating an RV object

![](img/931ae0131a3043a96531f0f62c6ccd8c_503_0.png)

Figure 10-28 Output of program in Figure 10-27

You already use multiple inheritance each time you include iostream in your C++ program. Each class derived from istream and ostream is derived from class ios. (Chapter 11 provides more details on multiple inheritance.)

Multiple inheritance made developing the RV class quicker than it would have been without the technique. Fields for identification number, make of vehicle, miles per gallon, number of bedrooms, and square feet did not have to be redefined in the RV class, because their definitions were already handled by the parent classes. Writing the details of the display() function was streamlined because much of the output had already been formatted in the parent class versions of the function. Of course, this example is short to help you follow the logic, but in a class with dozens or even hundreds of members, you can imagine that the time saved by inheriting from already developed classes would be even greater.

## TWO TRUTHS AND A LIE: USING MULTIPLE INHERITANCE

- 1. Single inheritance occurs when a child class derives from a single parent.
- 2. Multiple inheritance occurs when a parent class has multiple child classes.
- 3. When a class inherits from two parents, both classes are listed after the colon in the class header, separated by a comma.

## DISADVANTAGES OF USING MULTIPLE INHERITANCE

Some programmers are vehemently opposed to using multiple inheritance. They may even insist that when multiple inheritance is needed, you should suspect a bad class design. Multiple inheritance is never required to solve a programming problem; the same results always can be achieved through single inheritance. For example, the RV class could be written to inherit from the Vehicle class alone, but could contain a Dwelling object as a data member instead of inheriting from two classes. (If your vision of an RV is that it “is a” Vehicle that contains a Dwelling, then this would be a superior approach. If your vision of an RV is that it “is a” Vehicle as well as a Dwelling, then multiple inheritance is more logical.)

One problem with multiple inheritance is that if two parent classes contain members with the same name (as with the display() function in the Vehicle and Dwelling classes), then you must use the resolution operator when working with those members. Even though the dilemma of identically named functions in two parent classes is resolved fairly easily, many programmers avoid multiple inheritance because of this type of problem.

You have learned that a derived class often must call its parent class constructor with an initialization list. A derived class with more than one parent must provide for the constructors of all parents, so the syntax can become quite long. The definition of a class that inherits from a single parent is almost always easier to understand and less prone to error than the definition of a class that inherits from two or more base classes.

As you advance in your programming career, you will have to decide when using multiple inheritance is appropriate. If you work as a programmer for an organization, there might be policies prohibiting or discouraging its use. However, in your own programs, if you need a class that truly “is a” member of two existing classes, you might be able to save a lot of development time by using multiple inheritance.

> As you'd expect, multiple inheritance is never required, consider that the C++ language-oriented programming languages like Java and SmallTalk allow only single inheritance, and manage quite nicely.
