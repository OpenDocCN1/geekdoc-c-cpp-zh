```
9 {
10 private:
11 string make; // The auto's make
12 int model; // The auto's year model
13 int mileage; // The auto's mileage
14 double price; // The auto's price
15
16 public:
17 // Default constructor
18 Automobile()
19 { make = "";
20 model = 0;
21 mileage = 0;
22 price = 0.0; }
23
24 // Constructor
25 Automobile(string autoMake, int autoModel,
26 int autoMileage, double autoPrice)
27 { make = autoMake;
28 model = autoModel;
29 mileage = autoMileage;
30 price = autoPrice; }
31
32 // Accessors
33 string getMake() const
34 { return make; }
35
36 int getModel() const
37 { return model; }
38
39 int getMileage() const
40 { return mileage; }
41
42 double getPrice() const
43 { return price; }
44 };
45 #endif
```

Notice that the class has a default constructor in lines 18 through 22, and a constructor that accepts arguments for all of the class's attributes in lines 25 through 30. The Automobile class is a complete class that we can create objects from. If we wish, we can write a program that creates instances of the Automobile class. However, the Automobile class holds only general data about an automobile. It does not hold any of the specific pieces of data that the dealership wants to keep about cars, pickup trucks, and SUVs. To hold data about those specific types of automobiles we will write derived classes that inherit from the Automobile class. The following shows the code for the Car class. (This file is also stored in the Student Source Code Folder Chapter 15\\Automobile.)

# Contents of Car. h

```
1 #ifndef CAR_H
2 #define CAR_H
3 #include "Automobile.h"
4 #include <string>
5 using namespace std;
```