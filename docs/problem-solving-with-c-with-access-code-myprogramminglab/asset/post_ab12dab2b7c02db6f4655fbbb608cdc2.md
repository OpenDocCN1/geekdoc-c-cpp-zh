
the time that center was compiled. The answer is that it can apply provided draw is a virtual function.

When you make a function virtual, you are telling the compiler, “I do not know how this function is implemented. Wait until it is used in a program, and then get the implementation from the object instance.” The technique of waiting until run-time to determine the implementation of a procedure is called **late binding** or **dynamic binding**. Virtual functions are the way C++ provides late binding. But enough introduction. We need an example to make this come alive (and to teach you how to use virtual functions in your programs). In order to explain the details of virtual functions in C++, we will use a simplified example from an application area other than drawing figures.

## Virtual Functions in C++

Suppose you are designing a record-keeping program for an automobile parts store. You want to make the program versatile, but you are not sure you can account for all possible situations. For example, you want to keep track of sales, but you cannot anticipate all types of sales. At first, there will be only regular sales to retail customers who go to the store to buy one particular part. However, later you may want to add sales with discounts, or mail-order sales with a shipping charge. All these sales will be for an item with a basic price and ultimately will produce some bill. For a simple sale, the bill is just the basic price, but if you later add discounts, then some kinds of bills will also depend on the size of the discount. Your program will need to compute daily gross sales, which intuitively should just be the sum of all the individual sales bills. You may also want to calculate the largest and smallest sales of the day or the average sale for the day. All these can be calculated from the individual bills, but the functions for computing the bills will not be added until later, when you decide what types of sales you will be dealing with. To accommodate this, we make the function for computing the bill a virtual function. (For simplicity in this first example, we assume that each sale is for just one item, although with derived classes and virtual functions we could, but will not here, account for sales of multiple items.)

Displays 15.8 and 15.9 contain the interface and implementation for the class Sale. All types of sales will be derived classes of the class Sale. The class Sale corresponds to simple sales of a single item with no added discounts or charges. Notice the reserved word virtual in the function declaration for the function bill (Display 15.8). Notice (Display 15.9) that the member function savings and the overloaded operator < both use the function bill. Since bill is declared to be a virtual function, we can later define derived classes of the class Sale and define their versions of the function bill, and the definitions of the member function savings and the overloaded operator <, which we gave with the class Sale, will use the version of the function bill that corresponds to the object of the derived class.

### DISPLAY 15.8 Interface for the Base Class Sale

```
1 //This is the header file sale.h.
2 //This is the interface for the class Sale.
3 //Sale is a class for simple sales.
4 #ifndef SALE_H
5 #define SALE_H
6
7 #include <iostream>
8 using namespace std;
9
10 namespace savitch
11 {
12
13 class Sale
14 {
15 public:
16 Sale();
17 Sale(double the_price);
18 virtual double bill() const;
19 double savings(const Sale& other) const;
20 //Returns the savings if you buy other instead of the calling object.
21 protected:
22 double price;
23
24 };
25
26 bool operator <(const Sale& first, const Sale& second);
27 //Compares two sales to see which is larger.
28 }//savitch
29 #endif // SALE_H
```

### DISPLAY 15.9 Implementation of the Base Class Sale (part 1 of 2)

```
1 //This is the implementation file sale.cpp
2 //This is the implementation for the class Sale.
3 //The interface for the class Sale is in
4 //the header file sale.h.
5 #include "sale.h"
6
7 namespace savitch
8 {
9 Sale::Sale() : price(0)
10 {
11 }
12
13 Sale::Sale(double the_price) : price(the_price)
14 {
```

### DISPLAY 15.9 Implementation of the Base Class Sale (part 2 of 2)

```
15     double Sale::bill() const
16     {
17         return price;
18     }
19
20     double Sale::savings(const Sale& other) const
21     {
22         return ( bill() - other.bill() );
23     }
24
25     bool operator <(const Sale& first, const Sale& second)
26     {
27         return (first.bill() < second.bill());
28     }
29 } //savitch
```

For example, Display 15.10 shows the derived class DiscountSale. Notice that the class DiscountSale requires a different definition for its version of the function bill. Nonetheless, when the member function savings and the overloaded operator < are used with an object of the class DiscountSale, they will use the version of the function definition for bill that was given

### DISPLAY 15.10 The Derived Class DiscountSale (part 1 of 2)

```
1     //This is the interface for the class DiscountSale.
2     #ifndef DISCOUNTSALE_H
3     #define DISCOUNTSALE_H        This is the file discountsale.h
4     #include "sale.h"
5
6     namespace savitch
7     {
8         class DiscountSale : public Sale
9         {
10       public:
11           DiscountSale();
12           DiscountSale(double the_price, double the_discount);
13           //Discount is expressed as a percent of the price.
14           virtual double bill() const;
15       protected:
16           double discount;
17       };//savitch
18
19    #endif //DISCOUNTSALE_H
```

> The keyword virtual is not required here, but it is good style to include it.

### DISPLAY 15.10 The Derived Class DiscountSale (part 2 of 2)

```
//This is the implementation for the class DiscountSale.
#include "discountsale.h"    This is the file discountsale.cpp

namespace savitch
{
    DiscountSale::DiscountSale() : Sale(), discount(0)
    {}
    DiscountSale::DiscountSale(double the_price, double the_discount)
        : Sale(the_price), discount(the_discount)
    {}
    double DiscountSale::bill( ) const
    {
        double fraction = discount/100;
        return (1 - fraction)*price;
    }
}//savitch
```

with the class DiscountSale. This is indeed a pretty fancy trick for C++ to pull off. Consider the function call d1.savings(d2) for objects d1 and d2 of class DiscountSale. The definition of the function savings (even for an object of the class DiscountSale) is given in the implementation file for the base class Sale, which was compiled before we ever even thought of the class DiscountSale. Yet, in the function call d1.savings(d2), the line that calls the function bill knows enough to use the definition of the function bill given for the class DiscountSale.

How does this work? In order to write C++ programs, you can just assume it happens by magic, but the real explanation was given in the introduction to this section. When you label a function virtual, you are telling the C++ environment, “Wait until this function is used in a program, and then get the implementation corresponding to the calling object.”

Display 15.11 gives a sample program that illustrates how the virtual function bill and the functions that use bill work in a complete program.

### DISPLAY 15.11 Use of a Virtual Function (part 1 of 2)

```
//Demonstrates the performance of the virtual function bill.
#include <iostream>
#include "sale.h" //Not really needed, but safe due to ifndef.
#include "discountsale.h"
using namespace std;
using namespace savitch;
```

### DISPLAY 15.11 Use of a Virtual Function (part 2 of 2)

```
int main()
{
   Sale simple(10.00); //One item at $10.00.
   DiscountSale discount(11.00, 10);//One item at $11.00 at 10% discount.

   cout.setf(ios::fixed);
   cout.setf(ios::showpoint);
   cout.precision(2);

   if (discount < simple)
   {
      cout << "Discounted item is cheaper.\n";
      cout << "Savings is $" << simple.savings(discount) << endl;
   }
   else
      cout << "Discounted item is not cheaper.\n";

   return 0;
}
```

### Sample Dialogue

Discounted item is cheaper.
Savings is $0.10

There are a number of technical details you need to know in order to use virtual functions in C++. We list them here:

- If a function will have a different definition in a derived class than in the base class and you want it to be a virtual function, you add the keyword virtual to the function declaration in the base class. You do not need to add the reserved word virtual to the function declaration in the derived class. If a function is virtual in the base class, then it is automatically virtual in the derived class. (However, it is a good idea to label the function declaration in the derived class virtual, even though it is not required.)
- The reserved word virtual is added to the function declaration and not to the function definition.
- You do not get a virtual function and the benefits of virtual functions unless you use the keyword virtual.

Since virtual functions are so great, why not make all member functions virtual? Almost the only reason for not always using virtual functions is
