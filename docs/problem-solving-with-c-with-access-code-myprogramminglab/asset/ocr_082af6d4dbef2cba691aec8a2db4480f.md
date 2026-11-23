# DISPLAY 15.9 Implementation of the Base Class Sale (part 2 of 2)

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
29 } //salesavitch
```

For example, Display 15.10 shows the derived class DiscountSale. Notice that the class DiscountSale requires a different definition for its version of the function bill. Nonetheless, when the member function savings and the overloaded operator < are used with an object of the class DiscountSale, they will use the version of the function definition for bill that was given

# DISPLAY 15.10 The Derived Class DiscountSale (part 1 of 2)

```
1     //This is the interface for the class DiscountSale.
2     #ifndef DISCOUNTSALE_H
3     #define DISCOUNTSALE_H        This is the file discountsale.h
4     #include "sale.h"
5
6     namespace salesavitch
7     {
8         class DiscountSale : public Sale
9         {
10        public:
11            DiscountSale();
12            DiscountSale(double the_price, double the_discount);
13            //Discount is expressed as a percent of the price.
14            virtual double bill() const;
15        protected:
16            double discount;
17        };//salesavitch
18
19    #endif //DISCOUNTSALE_H
```

> The keyword virtual is not required here, but it is good style to include it.