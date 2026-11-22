# # USING MULTIPLE INHERITANCE

A base class may have many derived classes. For example, a company might create an Employee base class, and derive SalariedEmployee, HourlyEmployee, and ContractEmployee classes from it. An InsurancePolicy class might be the basis for AutomobileInsurancePolicy, HomeownersInsurancePolicy, HealthInsurancePolicy, and LifeInsurancePolicy classes. When a child class derives from a single parent, you are using single inheritance.

A child class also can derive from more than one base class; this type of inheritance is called multiple inheritance. For example, suppose you work for a financial services company and have already developed two classes on which you make loans: the classes are named Vehicle and Dwelling. The Vehicle class contains data members such as a vehicle identification number, make, and number of miles the vehicle can travel on a gallon of gas. The Dwelling class contains data members such as number of bedrooms and area in square feet. The two classes are defined in Figures 10-24 and 10-25.

```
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