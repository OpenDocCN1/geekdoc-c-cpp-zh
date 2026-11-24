```
using namespace std;

int main ()
{
    Name herName("Susy", "Sunshine", "Smith");
    Name hisName("Marvin", "Moonlight", "Morgan");
    cout << "Her name is " << herName.GetFirstName() << " "
         << herName.GetMiddleName()
         << " " << herName.GetLastName() << endl;
    cout << "Her middle initial is " << herName.GetMiddleInitial()
         << endl;
    cout << "His name is " << hisName.GetFirstName() << " " << " "
         << hisName.GetMiddleName()
         << " " << hisName.GetLastName() << endl;
    switch (hisName.ComparedTo(herName))
    {
        case BEFORE: cout << "His name comes before her name" << endl;
                     break;
        case SAME:   cout << "His name and her name are the same"
                     << endl;
                     break;
        case AFTER:  cout << "His name comes after her name" << endl;
    }
    return 0;
}
```

Finally, here, is the output:

![](bbox=[0.07, 0.51, 0.82, 0.62])

> QUICK CHECK
> 12.6.1 Does the Name ADT create instances of mutable or immutable objects? (pp. 635–638)
> 12.6.2 What are the observer methods of the Name ADT? (p. 635)

# 12.7 Composition

Two classes typically exhibit one of three relationships: They are independent of each other, they are related by inheritance, or they are related by composition. Here we cover composition: the relationship in which the internal data of one class includes an object of another class as a data member. Stated another way, an object is contained within another object.
C++ does not have (or need) any special language notation for one class to declare an object of one class to be one of the data members of another class. Let’s look at an example.

> Composition. The relationship between classes in which one class contains an instance of another class as one of its attributes.