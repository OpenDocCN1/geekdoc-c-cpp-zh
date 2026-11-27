```
cout << "We have the following truck in inventory: \n"
<< "truck.getModel() << " " << truck.getMake()
<< " with " << truck.getDriveType()
<< " drive type and " << truck.getMileage()
<< " miles.\nPrice: $" << truck.getPrice()
<< endl << endl;

cout << "We have the following SUV in inventory: \n"
<< "suv.getModel() << " " << suv.getMake()
<< " with " << " << suv.getMileage() << " miles and "
<< "suv.getPassengers()" << " passenger capacity.\n"
<< "Price: $" << suv.getPrice() << endl;

return 0;
}
```

# Program Output

We have the following car in inventory:
2007 BMW with 4 doors and 50000 miles.
Price: $15000.00

We have the following truck in inventory:
2006 Toyota with 4WD drive type and 40000 miles.
Price: $12000.00

We have the following SUV in inventory:
2005 Volvo with 30000 miles and 5 passenger capacity.
Price: $18000.00

# Checkpoint

myprogramminglab www.myprogramminglab.com

15.7 What will the following program display?

```
#include <iostream>
using namespace std;

class Sky
{
public:
   Sky()
   {
      cout << "Entering the sky.\n"; }
   ~Sky()
   {
      cout << "Leaving the sky.\n"; }
};

class Ground : public Sky
{
public:
   Ground()
   {
      cout << "Entering the Ground.\n"; }
   ~Ground()
   {
      cout << "Leaving the Ground.\n"; }
};
```