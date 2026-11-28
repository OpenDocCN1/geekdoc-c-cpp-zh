
## Program 7-10 (continued)

```cpp
8 class InventoryItem
9 {
10 private:
11 int partNum; // Part number
12 string description; // Item description
13 int onHand; // Units on hand
14 double price; // Unit price
15
16 public:
17
18 void storeInfo(int p, string d, int oH, double cost); // Prototype
19
20 int getPartNum() const // The get functions have all been made
21 { return partNum; } // const functions. This ensures they
22 // cannot alter any class member data.
23
24 string getDescription() const
25 { return description; }
26
27 int getOnHand() const
28 { return onHand; }
29
30 double getPrice() const
31 { return price; }
32 };
33
34 // Implementation code for InventoryItem class function storeInfo
35 void InventoryItem::storeInfo(int p, string d, int oH, double cost)
36 {
37 partNum = p;
38 description = d;
39 onHand = oH;
40 price = cost;
41 }
42
43 // Function prototypes for client program
44 InventoryItem createItem(); // Returns an InventoryItem object
45 void showValues (const InventoryItem&); // Receives a reference to an
46 // InventoryItem object
47
48 //************************** main *******************************
49 int main()
50 {
51 InventoryItem part = createItem();
52 showValues(part);
53 return 0;
54 }
54 /********************************************************************
55 *
56 * This function stores user input data in the members of a *
57 * locally defined InventoryItem object, then returns it. *
58 *********************************************************************/
59 InventoryItem createItem()
60 {
61 InventoryItem tempItem; // Local InventoryItem object
62 int partNum; // Local variables to hold user input
63 string description;
64 int qty;
65 double price;
66
67 // Get the data from the user
68 cout << "Enter data for the new part number \n";
69 cout << "Part number: ";
70 cin >> partNum;
71
72 cout << "Description: "; // Move past the '\n' left in the
73 cin.get(); // input buffer by the last input
74 getline(cin, description);
75 cout << "Quantity on hand: ";
76 cin >> qty;
77 cout << "Unit price: ";
78 cin >> price;
79
80 // Store the data in the InventoryItem object and return it
81 tempItem.storeInfo(partNum, description, qty, price);
82 return tempItem;
83 }
84
85 /********************************************************************
86 * showValues
87 * This function displays the member data in the InventoryItem *
88 * object passed to it. Because it was passed as a constant *
89 * reference, showValues accesses the original object, not a *
90 * copy, but it can only call member functions declared to be *
91 * const. This prevents it from calling any mutator functions. *
92 *********************************************************************/
93 void showValues(const InventoryItem &item)
94 {
95 cout << fixed << showpoint << setprecision(2) << endl;
96 cout << "Part Number : " << item.getPartNum() << endl;
97 cout << "Description : " << item.getDescription() << endl;
98 cout << "Units On Hand: " << item.getOnHand() << endl;
99 cout << "Price : $" << item.getPrice() << endl;
100 }
```

Program Output is the Same as for Program 7-9.

## Checkpoint

- 7.15 A private class member function can be called by
  - A) any other function
  - B) only public functions in the same class
  - C) only private functions in the same class
  - D) any function in the same class

- 7.16 When an object is passed to a function, a copy of it is made if the object is
  - A) passed by value
  - B) passed by reference
  - C) passed by constant reference
  - D) any of the above

- 7.17 If a function receives an object as an argument and needs to change the object's member data, the object should be
  - A) passed by value
  - B) passed by reference
  - C) passed by constant reference
  - D) none of the above

- 7.18 True or false: Objects can be passed to functions, but they cannot be returned by functions.

- 7.19 True or false: When an object is passed to a function, but the function is not supposed to change it, it is best to pass it by value.

## 7.10 Object Composition

**CONCEPT:** It is possible for a class to have a member variable that is an instance of another class.

Sometimes it's helpful to nest an object of one class inside another class. For example, consider the following declarations:

```cpp
class Rectangle
{
private:
   double length;
   double width;
public:
   void setLength(double);
   void setWidth(double);
   double getLength();
   double getWidth();
   double getArea();
};
```

```cpp
class Carpet
{
    private:
        double pricePerSqYd;        // size is an instance of
        Rectangle size;             // the Rectangle class
    public:
        void setPricePerYd(double p);
        void setDimensions(double l, double w);
        double getTotalPrice();
};
```

Notice that the carpet class has a member variable named size, which is an instance of the Rectangle class. The Carpet class can use this object to store the room dimensions and to compute the area for a carpet purchase. Figure 7-4 illustrates how the two classes are related. When one class is nested inside another like this, it is called object composition.

## Figure 7-4

![](img/9245f44394d422ccff065269d9e9978e_469_0.png)

Program 7-11 uses these two classes to create an application that computes carpet sale prices.

## Program 7-11

```cpp
1 // This program nests one class inside another. It has a class
2 // with a member variable that is an instance of another class.
3 #include <iostream>
4 using namespace std;
5
6 class Rectangle
7 {
8     private:
9         double length;
10        double width;
11 public:
12 void setLength(double len)
13 { length = len; }
14
15 void setWidth(double wid)
16 { width = wid; }
17
18 double getLength()
19 { return length; }
20
21 double getWidth()
22 { return width; }
23
24 double getArea()
25 { return length * width; }
26 };
27
28 class Carpet
29 {
30 private:
31 double pricePerSqYd;
32 Rectangle size; // size is an instance of
33 // the Rectangle class
34 public:
35 void setPricePerSqYd(double p)
36 { pricePerSqYd = p; }
37
38 void setDimensions(double len, double wid)
39 { size.setLength(len/3); // Convert feet to yards
40 size.setWidth(wid/3);
41 }
42
43 double getTotalPrice()
44 { return (size.getArea() * pricePerSqYd); }
45 };
46
47 // ***************** Client Program *****************
48 int main()
49 {
50 Carpet purchase; // This variable is a Carpet object
51 double pricePerYd;
52 double length;
53 double width;
54
55 cout << "Room length in feet: ";
56 cin >> length;
57 cout << "Room width in feet : ";
58 cin >> width;
59 cout << "Carpet price per sq. yard: ";
60 cin >> pricePerYd;
61 purchase.setDimensions(length, width);
62 purchase.setPricePerYd(pricePerYd);
63
64 cout << "\nThe total price of my new " << length << " x " << width
65 << " carpet is $" << purchase.getTotalPrice() << endl;
66
67 return 0;
68
69 }
```

Program Output with Example Input Shown in Bold

```
Room length in feet: 16.5[Enter]
Room width in feet : 12[Enter]
Carpet price per sq. yard: 22.49[Enter]

The total price of my new 16.5 x 12 carpet is $494.78
```

Let's take a closer look at Program 7-11. Notice that the client program, which defines purchase, a Carpet object, only uses it to call Carpet class functions, not Rectangle class functions. It does not even know that the Carpet class has a Rectangle object inside it. Notice also, in lines 39, 40, and 44, how Carpet class functions call Rectangle functions. Just as the user program calls Carpet functions through the name of its Carpet object, the Carpet class functions must call Rectangle functions through the name of its Rectangle object. The Rectangle object, defined in line 32, is named size. That is why the Carpet class functions call like this:

```cpp
size.getArea()
```

## Checkpoint

- 7.20 Assume a Map class has a member variable named position that is an instance of the Location class. The Location class has a private member variable named latitude and a public member function called getLatitude. Which of the following lines of code would correctly get and return the value stored in latitude?
  - A) return Location.latitude;
  - B) return Location.getLatitude();
  - C) return position.latitude;
  - D) return position.getLatitude();

- 7.21 Write a class declaration for a class named Circle, which has the data member radius, a double, and member functions setRadius and getArea. Write the code for these as inline functions.
