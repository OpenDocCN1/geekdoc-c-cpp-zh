

## 程序 11-4（续）

```cpp
// Create the division and auxiliary offices
Budget divisions[N_DIVISIONS];
Aux auxOffices[N_DIVISIONS];
cout << "\nEnter the budget requests for the divisions and "
     << " (their auxiliary offices as prompted:\n";
for (int count = 0; count < N_DIVISIONS; count++)
{
   double bud;
   cout << "Division " << (count + 1) << ": ";
   cin >> bud;
   divisions[count].addBudget(bud);
   cout << "Division " << (count + 1) << "'s auxiliary office: ";
   cin >> bud;
   auxOffices[count].addBudget(bud);
}
// Print the budgets
cout << setprecision(2);
cout << showpoint << fixed;
cout << "\nHere are the division budget requests:\n";
for (int count = 0; count < N_DIVISIONS; count++)
{
   cout << "\tDivision: " << (count + 1) << "\t\t$";
   cout << setw(7);
   cout << divisions[count].getDivBudget() << endl;
   cout << "\tAuxiliary Office of Division " << (count+1);
   cout << "\t\t$";
   cout << auxOffices[count].getDivBudget() << endl;
}
// Print total requests
cout << "\nTotal Requests (including main office): $";
cout << Budget::getCorpBudget() << endl;
return 0;
}
```

## 程序输出（示例输入以粗体显示）

Enter the main office's budget request: 100000[Enter]
Enter the budget requests for the divisions and
their auxiliary offices as prompted:
Division 1: 100000[Enter]
Division 1's auxiliary office: 50000[Enter]
Division 2: 200000[Enter]
Division 2's auxiliary office: 40000[Enter]
Division 3: 300000[Enter]
Division 3's auxiliary office: 70000[Enter]
Division 4: 400000[Enter]
Division 4's auxiliary office: 65000[Enter]
Here are the division budget requests:
Division: 1 $ 100000.00
Auxiliary Office of Division 1 $ 50000.00
Division: 2 $ 200000.00
Auxiliary Office of Division 2 $ 40000.00
Division: 3 $ 300000.00
Auxiliary Office of Division 3 $ 70000.00
Division: 4 $ 400000.00
Auxiliary Office of Division 4 $ 65000.00
Total Requests (including main office): $ 1325000.00

NOTE: As mentioned before, it is possible to make an entire class a friend of another class. The Budget class could make the Aux class its friend with the following declaration:
friend class Aux;
This may not be a good idea, however. Every member function of Aux (including ones that may be added later) would have access to the private members of Budget. The best practice is to declare friends only those functions that must have access to the private members of the class.

## Checkpoint

- 11.1 What is the difference between an instance member variable and a static member variable?
- 11.2 Static member variables are declared inside the class declaration. Where are static member variables defined?
- 11.3 Does a static member variable come into existence in memory before, at the same time as, or after any instances of its class?
- 11.4 What limitation does a static member function have?
- 11.5 What action is possible with a static member function that isn't possible with an instance member function?
- 11.6 If class X declares function f as a friend, does function f become a member of class X?
- 11.7 Suppose that class Y is a friend of class X, meaning that the member functions of class Y have access to all the members of class X. Should the friend keyword appear in class Y's declaration or in class X's declaration?

## 11.4 Memberwise Assignment

CONCEPT: The = operator may be used to assign one object to another, or to initialize one object with another object's data. By default, each member of one object is copied to its counterpart in the other object.

Like other variables (except arrays), objects may be assigned to each other using the = operator. As an example, consider Program 11-5, which uses a Rectangle class similar to the one discussed in Chapter 7:

```cpp
// This program demonstrates object assignment.
#include <iostream>
using namespace std;

class Rectangle
{
   private:
   double width, length;
   public:
   Rectangle(double width, double length)
   {
      this->width = width;
      this->length = length;
   }
   double getWidth() const { return width; }
   double getLength() const { return length; }
   void output() const
   {
      cout << "Width is " << width << ", "
           << "Length is " << length << endl;
   }
};

int main()
{
  // Set up two rectangle objects
  Rectangle box1(10, 20), box2(5, 10);

  // Display the rectangle objects
  cout << "Before the assignment:\n";
  cout << "Box 1 data:\t"; box1.output();
  cout << "Box 2 data:\t"; box2.output();

  // Assignment
  box2 = box1;

  // Display the rectangle objects
  cout << "\nAfter the assignment:\n";
  cout << "Box 1 data:\t"; box1.output();
  cout << "Box 2 data:\t"; box2.output();
  return 0;
}
```

## Program Output

Before the assignment:
Box 1 data: Width is 10, Length is 20
Box 2 data: Width is 5, Length is 10

After the assignment:
Box 1 data: Width is 10, Length is 20
Box 2 data: Width is 10, Length is 20

As you can see, the statement

```
box2 = box1
```

copied the width and length variables of box1 directly into the width and length variables of box2.

Memberwise assignment also occurs when one object is initialized with another object's values. Remember the difference between assignment and initialization: assignment occurs between two objects that already exist, and initialization happens to an object being created. Consider the following program segment:

```
Rectangle box1(10, 50);
Rectangle box2 = box1;
```

The second statement defines a Rectangle object box2 and initializes it to the values stored in box1. Because memberwise assignment takes place, the box2 object will contain the same values as the box1 object.

## 11.5 Copy Constructors

CONCEPT: A copy constructor is a special constructor that is called whenever a new object is created and initialized with the data of another object of the same class.

Many times it makes sense to create an object and have it start out with its data being the same as that of another, previously created object. For example, if Mary and Joan live in the same house and an address object for Mary has already been created, it makes sense to initialize Joan's address object to a copy of Mary's. In particular, suppose we have the following class to represent addresses:

```cpp
class Address
{
private:
   string street;
public:
    Address() { street = ""; }
    Address(string st) { setStreet(st); }
    void setStreet(string st) { street = st; }
    string getStreet() const { return street; }
};
```

We could then create Mary's address and then initialize Joan's address to a copy of Mary's using the following code:

```
Address mary("123 Main St");
Address joan = mary;
```

Recall that a constructor must execute whenever an object is being created. When an object is created and initialized with another object of the same class, the compiler automatically calls a special constructor, called a copy constructor, to perform the initialization using the existing object's data. This copy constructor can be specified by the programmer, as we will shortly show.

### The Default Copy Constructor

If the programmer does not specify a copy constructor for the class, then the compiler automatically calls a default copy constructor. This default copy constructor simply copies the data of the existing object to the new object using memberwise assignment.

Most of the time, the default copy constructor provides the kind of behavior that we want. For example, if after initializing Joan's address with Mary's, Joan later moves out and gets her own place, we can change Joan's address without affecting Mary's. This is illustrated in Program 11-6.

```cpp
// This program demonstrates the operation of the
// default copy constructor.
#include <iostream>
#include <string>
using namespace std;

class Address
{
   private:
     string street;
   public:
      Address() { street = ""; }
      Address(string st) { setStreet(st); }
      void setStreet(string st) { street = st; }
      string getStreet() const { return street; }
};

int main()
{
   // Mary and Joan live at same address
```

