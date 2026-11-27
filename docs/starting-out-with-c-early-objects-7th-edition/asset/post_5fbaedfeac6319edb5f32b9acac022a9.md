
InventoryItem functions that also have the key word const listed in their function prototype and header, like this:

double getPrice() const;

If showValues tried to call any other InventoryItem functions, a compiler error would occur. Notice that when showValues is modified to have a constant reference parameter, only the function prototypes and headers are changed to include the word const. The body of the showValues function and the call to showValues do not change.

## Returning an Object from a Function

Just as functions can be written to return an int, string, double, or other data type, they can also be designed to return an object. In this case the function normally creates a local instance of the class, sets its data members, and then returns it. Here is an example of how the InventoryItem object used in Program 7-9 could be created within the showValues function and then returned to the calling function.

```
InventoryItem::initialize()
{
    InventoryItem tempPart; // local InventoryItem object
    int partNum; // local variables to
    string description; // hold part
    double price; // data
    int qty;

    // Code to get the data from the user goes here.
    tempPart.setData(partNum, description, qty, price);
    return tempPart;
}
```

The main function could then create part like this:

InventoryItem part = initialize();

Program 7-10 revises Program 7-9 to incorporate the techniques we have just discussed. The function previously named showValue is renamed getValue(), as it now creates an InventoryItem object and returns it to main. The showValue function now receives part as a constant reference, instead of having it passed by value, as before.

## Program 7-10

```
// This program uses a constant reference parameter.
// It also illustrates how to return an object from a function.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

class InventoryItem
{
   private:
      int partNum; // Part number
      string description; // Item description
      double onHand; // Units on hand
      double price; // Unit price
   public:
      // Default constructor
      InventoryItem(int p, string d, int oh, double cost) // Prototype
      {
         partNum = p; // Get the part number
         description = d; // Get the description
         onHand = oh; // Get the units on hand
         price = cost; // Get the unit cost
      }
      // The following prototype causes
      // compiler errors because they attempt
      // to alter any class member data.
      void setPartNum(int); // Prototype
      void setDescription(string); // Prototype
      void setOnHand(int); // Prototype
      double getPartNum() const
      {
         return partNum;
      }
      double getPrice() const
      {
         return price;
      }
};

// Implementation code for InventoryItem class functions starts here.
void InventoryItem::setPartNum(int p, string d, int oh, double cost)
{
   partNum = p;
   description = d;
   onHand = oh;
   price = cost;
   return price * cost;
}

// Function prototypes for client program
InventorySystem createSystem(); // Returns an InventorySystem object
void showInventory( const InventorySystem& ); // Receives a reference to an
void showMenu( const InventorySystem& ); // InventorySystem object

// *************************** main ***************************
int main()
{
InventorySystem part = createSystem();
showInventory(part);
showMenu(part);
return 0;
}

// *************************** createSystem ***************************
InventorySystem createSystem()
{
// This function stores some data in the members of a
// locally defined InventorySystem object, then returns it.
InventorySystem temp;

InventorySystem tempItem; // Local InventorySystem object
int partNum; // Local variables to hold user input,
string description;
int onHand;
double price;

// Get the data from the user
cout << "Enter data for the new part number: ";
70 cout << "Part number: ";
71 cin >> partNum;
72
73 // Get the part's description.
74 cout << "Description: ";
75 getline(cin, description); // Input buffer by the last input
76 getline(cin, description);
77
78 // Get the quantity on hand.
79 cout << "Quantity on hand: ";
80 cin >> qty;
81
82 // Get the price.
83 cin >> price;
84
85 // Store the data in the InventoryItem object and return it
86 tempItem.setInfo(partNum, description, qty, price);
87 return tempItem;
88 }
89
90 //**********************************************************
91 // Definition of member function showInv. *
92 // This function displays the data *
93 // held in the InventoryItem structure *
94 // passed to it. Because it is passed as a const *
95 // reference, the function cannot modify the *
96 // copy, but it can call only member functions declared to be *
97 // const. This prevents it from calling any mutator functions. *
98 //**********************************************************
99 void showInv(const InventoryItem &item)
100 {
101 cout << fixed << showpoint << setprecision(2);
102 cout << "Part Number: " << item.getPartNum() << endl;
103 cout << "Description: " << item.getDescription() << endl;
104 cout << "Units On Hand: " << item.getQtyOnHand() << endl;
105 cout << "Price: $" << item.getPrice() << endl;
106 }
```

Program Output is the Same as for Program 7-9

## Checkpoint

7.15 A private class member function can be called by
- A) any other function
- B) only public functions in the same class
- C) only private functions in the same class
- D) any function in the same class

7.16 When an object is passed to a function, a copy of it is made if the object is
- A) passed by value
- B) passed by reference
- C) passed by constant reference
- D) any of the above

7.17 If a function receives an object as an argument and needs to change the object's member data, the object should be
- A) passed by value
- B) passed by reference
- C) passed by constant reference
- D) none of the above

7.18 True or false: Objects can be passed to functions, but they cannot be returned by functions.

7.19 True or false: When an object is passed to a function, but the function is not supposed to change it, it should be passed by value.

## 7.10 Object Composition

CONCEPT: It is possible for a class to have a member variable that is an instance of another class.

Sometimes it's helpful to nest an object of one class inside another class. For example, consider the following declarations:

```
class Rectangle
{
private:
    double length;
    double width;
public:
    void setData(double, double);
    void setWidth(double);
    void setLength(double);
    double getWidth();
    double getLength();
};
class Carpet
{
private:
    double pricePerSqYd; // price per sq yd
    Rectangle size; // the Rectangle
public:
    void setWidth(double width);
    void setLength(double length);
    double getPricePerSqYd();
    double getTotalPrice();
};
```

Notice that the Carpet class has a member variable named size, which is an instance of the Rectangle class. The Carpet class can use this object to store the room dimensions and to compute the area for a carpet purchase. Figure 7-4 illustrates how the two classes are related.

## Figure 7-4

![](img/c9f24889fd2f47832bbfd58a740f2229_698_0.png)

When one class is nested inside another like this, it is called object composition.

Program 7-11 uses these two classes to create an application that computes carpet sale prices.

## Program 7-11

```
1 // This program uses one class inside another. It has a class
2 // with a member variable that is an instance of another class.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 class Rectangle
8 {
9 private:
10 double length;
11 double width;
12
13 public:
14 Rectangle(double len, double wid)
15 { length = len;
16 width = wid;
17 }
18
19 void setWidth(double w)
20 { width = w; }
21
22 double getLength()
23 { return length; }
24
25 double getWidth()
26 { return width; }
27
28 double getArea()
29 { return length * width; }
30 };
31
32 class Carpet
33 {
34 private:
35 double pricePerSqYd;
36 Rectangle size; // size is an instance of
37 // the Rectangle class
```
