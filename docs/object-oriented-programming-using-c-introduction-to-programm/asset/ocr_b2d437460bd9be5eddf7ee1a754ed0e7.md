```
class Person
{
    protected:
        int idNum;
        string lastName;
        string firstName;
    public:
        void setFields(int, string, string);
        void outputData();
        int getId();
};
void Person::setFields(int num, string last, string first)
{
    idNum = num;
    lastName = last;
    firstName = first;
}
void Person::outputData()
{
    cout << "ID #" << idNum << " Name: " <<
        FirstName << " " << lastName << endl;
}
int Person::getId()
{
    return idNum;
}
```

Figure 10-12 The Person class

Suppose you create a class named Employee that derives from Person. The Employee class inherits the members of Person, so every Employee has an idNum, lastName, and firstName; additionally, Employee includes a department number and an hourly pay rate. The Employee class also includes a new setFields() function because it has additional data members—a department number and pay rate—that must be accommodated. Figure 10-13 shows the definition of the Employee class. The shaded setFields() function has the same name as the setFields() function in the parent class, but has an extended argument list so that values can be assigned for department number and pay.

```
class Employee : public Person
{
    private:
        int dept;
        double hourlyRate;
    public:
        void setFields(int, string, string, int, double);
    :
```

Figure 10-13 The Employee class definition