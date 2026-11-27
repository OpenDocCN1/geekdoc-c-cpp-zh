
## Aggregation, Composition, and Object Lifetimes

Because many people will "have" the same country, the has-a relationship between Person and a Country should not be implemented by embedding an instance of the Country class inside every Person object. Because many people share the same country of residence, implementing the has-a relation by containment will result in unnecessary duplication of data and waste memory. In addition, if the name of a country changes, objects have to be updated whenever a country has a change in any of its data. Using a pointer to implement the has-a relation avoids these problems. Here is a version of the Person class, modified to include a pointer to the country of residence:

```cpp
class Person {
    string name;
    Date birthDate;
    Date deathDate;
    Country *pCountry; // Pointer to country of residence
public:
    Person(const string& name, int birthMonth, int birthDay, int birthYear,
           Country* pC);
    ~Person();
};
```

Composition is a term used to describe special cases of aggregation in which the lifetime of the owned object coincides with the lifetime of its owner. A good example of composition is when a class C contains a member that is an object of another class D. The lifetime of D is tied to the lifetime of C: the D object is created, and is destroyed when the containing C object is destroyed or goes out of scope. Another example of composition is when a class C contains a pointer to a D object, and the D object is created by the C constructor and destroyed by the C destructor.

The following program features modified versions of the above classes designed to illustrate aggregation, composition, and object lifetimes. Each class has a constructor to announce the creation of its objects and a destructor to announce their demise. The Person class has a static member

```cpp
int Person::objectCount = 0;
```

that is used to generate numbers assigned to Person objects as they are created. These numbers serve as a sort of universal personal identification number, much as social security numbers are used to identify people in the United States. The numbers are stored in an int field of the person and date classes, and are used to identify objects being created or destroyed. Each dateOfBirth object carries the same personID number as the Person object that contains it.

### Program 11-17

```cpp
// This program illustrates aggregation, composition
// and object lifetimes.

#include <iostream>
using namespace std;

class Date
{
string month;
int day, year;
public:
Date(int m, int d, int y) // ID of person whose birthday this is.
{
month=m; day=d; year=y; int id;
cout<<"Person "<<id<<" created.\n";
}
~Date()
{
cout << "Person "<< id << " has been destroyed.\n";
}
};

class Country
{
string name;
public:
Country(string name) : name(name)
{
cout << "A Country object has been created.\n";
}
~Country()
{
cout << "A Country object has been destroyed.\n";
}
};

class Person
{
private:
string name;
Date dateOfBirth;
string pID; // Person identification number (PID)
Country *pCountry;
public:
Person(string name, string month, int day, int year, Country* pC)
:dateOfBirth(month, day, year),
pCountry(pC)
{
++count;
cout << "Person object "
<< "Person" << " has been created." << endl;
Person::uniquePersonID++;
}
~Person()
{
cout << "Person object "
<< "<unknown>" << " has been destructed." << endl;
}
static int uniquePersonID; // Used to generate PID
};

// Define the static class variable
int Person::uniquePersonID = 1;
int main()
{
// Create a Country object
Country usa("USA");
// Create two Person objects
Person* p1 = new Person("Peter Lee", "January", 1, 1995, usa);
Person* p2 = new Person("Mary Lee", "May", 15, 1992, usa);
Person p3("Tom Outafon", "May", 15, 1992, usa);
cout << "Now there are two people." << endl;

// Delete the first person
delete p1;
// Now there is only one...
// The second person will go out of scope when main returns
}
```

Program Output
A Date-of-Birth object has been created.
A Person object for person 1 has been created.
Person object 1 has been created.
Date-of-Birth object for person 2 has been created.
Person object 2 has been created.
Person object 1 has been destroyed.
Date-of-Birth object for person 1 has been destroyed.
There are two people.
Now there is only one person.
Date-of-Birth object for person 1 has been destroyed.
Person object 1 has been destroyed.
There is only one person.
Date-of-Birth object for person 2 has been destroyed.
Person object 2 has been destroyed.
A country object has been destroyed.

The relationship between the `DateOfBirth` objects and the `Person` objects that contain them is an example of composition. As you can see from the program output, those `Date` objects are created at the same time, and die at the same time, as the `Person` objects that own them. Aggregation in its more general form is exemplified by the `has-a` relationship between `Person` and `Country`.

By looking at the `point` member function, you can see an example of how the member functions of the enclosing class can access the member functions of the contained class.

## The Has-A Relation

When one class contains an instance of a second class, the first class is said to sustain a `has-a` relation to the second. For example, the `Acquaintance` class has a `Date` class in the form of its `dob` member, while the `Date` class has a `string` object in the form of its `month` member. The `has-a` relation is important in modeling relationships among classes and objects during the design of an object-oriented system. Another important relation between classes in a program is the is-a relation, which we will discuss in a later section after we have discussed the concept of inheritance. Thus object composition realizes the has-a relation, while, as we will see later, inheritance is a way of realizing the is-a relation.

## 11.10 Inheritance

### Generalization and Specialization

In the real world you can find many objects that are specialized versions of other more general objects. For example, the term “insect” describes a very general type of creature that has certain characteristics. Bees, grasshoppers and bumblebees are insects; they have all the general characteristics of an insect. In addition, they have special characteristics of their own. For example, the grasshopper has its jumping ability, and the bumblebee has its stinger. Grasshoppers and bumblebees are specialized versions of an insect. This is illustrated in Figure 11-5.

Figure 11-5

![](img/c9f24889fd2f47832bbfd58a740f2229_1182_0.png)

In addition to the common insect characteristics, the bumblebee has its own characteristics such as the ability to sting.

In addition to the common insect characteristics, the grasshopper has its own characteristics such as the ability to jump.

### Inheritance and the is-a Relationship

When one object is a specialized version of another object, there is an is-a relationship between them. For example, a grasshopper is an insect. Here are a few other examples of the is-a relationship:

- A circle is a shape.
- A mobile is a vehicle.
- A rectangle is a shape.

When an is-a relationship exists between objects, it means that the specialized object has all of the characteristics of the general object, plus additional characteristics that make it special. In object-oriented programming, inheritance is used to create an is-a relationship between classes.

Inheritance involves a base class and a derived class. The base class is the general class and the derived class is the specialized class. The derived class is based on, or derived from, the base class. You can think of the base class as the parent and the derived class as the child. This is illustrated in Figure 11-6.

![](img/c9f24889fd2f47832bbfd58a740f2229_1183_0.png)

The derived class inherits the member variables and member functions of the base class without any of them being rewritten. Furthermore, new member variables and functions may be added to the derived class to make it more specialized than
