When you use the Employee class defined in Figure 10-13 to instantiate an Employee object with a statement such as Employee worker;, then the call to worker.setFields(); uses the child class function with the name setFields (). When used with a child class object, the child class function overloads the parent class version because it uses a different number of arguments. On the other hand, the statement worker.outputData(); uses the parent class function because no child class function has the name outputData (). Figure 10-16 shows both complete classes and a main () function that creates two objects—a Person object and an Employee object. Each object uses a unique setFields () function, but uses the same outputData () function. The output is shown in Figure 10-17.

```
#include<iostream>
#include<string>
using namespace std;
class Person
{
private:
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
    cout << " ID# " << idNum << " Name: " <<
    firstName << " " << lastName << endl;
}
int Person::getId()
{
    return idNum;
}
```

# Figure 10-16 Program using a Person and an Employee (continued)