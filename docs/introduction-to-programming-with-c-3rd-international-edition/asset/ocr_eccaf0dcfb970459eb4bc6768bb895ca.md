```
53     double BMI::getWeight() const
54     {
55         return weight;
56     }
57
58     double BMI::getHeight() const
59     {
60         return height;
61     }
62     }
```

The mathematic formula for computing the BMI using weight and height is given in Section 3.7, “Case Study: Computing Body Mass Index.” The instance function getBMI() returns the BMI. Since the weight and height are instance data fields in the object, the getBMI() function can use these properties to compute the BMI for the object. The instance function getStatus() returns a string that interprets the BMI. The interpretation is also given in Section 3.7.

This example demonstrates the advantages of using the object-oriented over the procedural paradigm. The procedural paradigm focuses on designing functions. The object-oriented paradigm couples data and functions together into objects. Software design using the object-oriented paradigm focuses on objects and operations on objects. The object-oriented approach combines the power of the procedural paradigm with an added dimension that integrates data with operations into objects.

In procedural programming, data and operations on the data are separate, and this methodology requires sending data to functions. Object-oriented programming places data and the operations that pertain to them within a single entity called an object; this approach solves many of the problems inherent in procedural programming. The object-oriented programming approach organizes programs in a way that mirrors the real world, in which all objects are associated with both attributes and activities. Using objects improves software reusability and makes programs easier to develop and easier to maintain.

# Procedural versus Object-Oriented Paradigms

# 10.21 What is the output of the following code?

```
#include <iostream>
#include <string>
#include "BMI.h"
using namespace std;

int main()
{
    string name("John Doe");
    BMI bmi(name, 18, 145, 70);
    name[0] = 'P';

    cout << "name from bmi.getName() is " << bmi.getName() <<
        endl;
    cout << "name is " << name << endl;

    return 0;
}
```

# 10.22 In the following code, what will be the output from a.s and b.k in the main function?

```
#include <iostream>
#include <string>
using namespace std;
```