
## YOU DO IT

### CREATING A CLASS WITH A CONSTRUCTOR

In the following set of steps, you create a class named Pizza. A constructor sets the default Pizza to cheese topping, a 12-inch diameter, and a price of $8.99. When a Pizza is instantiated, the user can override these default values in response to prompts.

- 1. Open a new file in your C++ editor and type the statements that include the header files you need.

```cpp
#include <iostream>
#include <string>
using namespace std;
```

- 2. Define the Pizza class to contain three variable fields (the topping, diameter, and price of the Pizza), and three constant fields (the standard topping, diameter, and price for Pizza objects). The class also contains three functions (a constructor, setValues(), and displayValues()). The constructor contains default values for each field within its argument list.

```cpp
class Pizza
{
   private:
      string topping;
      int diameter;
      double price;
      const static string STDTOP;
      const static int STDSIZE;
      const static double STDPrice;
   public:
      Pizza(const string = STDTOP, const int = STDSIZE,
            const double = STDPrice);
      void setValues();
      void displayValues();
};
```

- 3. After the class definition, provide values for the three class constants.

```cpp
const string Pizza::STDTOP = "cheese";
const int Pizza::STDSIZE = 12;
const double Pizza::STDPrice = 8.99;
```

- 4. Write the Pizza constructor, which assigns each constructor argument to the appropriate class field. (Note that because the argument name for price was chosen to be the same as the field name, it is necessary to use the this pointer with the field.)

```cpp
Pizza::Pizza(const string top, const int size,
             const double price)
{
    topping = top;
    diameter = size;
    this->price = price;
}
```

- 5. Write the displayValues() function, which produces a single line of output.

```cpp
void Pizza::displayValues()
{
    cout << "a " << diameter << " inch " << topping <<
           " pizza. Price $" << price << endl;
}
```

- 6. Write the setValues() function, which prompts the user for a topping and a size. Any topping other than cheese increases the Pizza price to $9.99. Any Pizza diameter greater than 12 increases the Pizza price by $1.50.

```cpp
void Pizza::setValues()
{
    const double TOPPINGPREMIUM = 1.00;
    const double SIZEPREMIUM = 1.50;
    cout << "Enter topping ";
    cin >> topping;
    if(topping != STDTOP)
        price = STDPrice + TOPPINGPREMIUM;
    cout << "Enter size ";
    cin >> diameter;
    if(diameter > STDSIZE)
        price += SIZEPREMIUM;
}
```

- 7. Write a main() function that tests the Pizza class. Create a Pizza object and display it to show the default values. (You can create a Pizza object using no constructor arguments because default values have been provided for each one.) Then prompt the user to accept or reject these default values. If the user does not respond with 'y' for "yes", use the setValues() function to assign new values to the Pizza's data fields. Finally, use the displayValues() function a second time to show the user the complete order, including the price.

```cpp
int main()
{
   Pizza aPizza;
   char standard;
   cout << "The standard pizza is: ";
   aPizza.displayValues();
   cout << "Let me take your order" << endl;
   cout << "Do you want the standard pizza - y or n? ";
   cin >> standard;
   if (standard == 'y')
      aPizza.setValues();
   cout << "Your order is ";
   aPizza.displayValues();
   return 0;
}
```

- 8. Save the file as Pizza.cpp in the Chapter08 folder of the data files provided with your book. Compile and run the program. When you choose the standard Pizza, the output looks like Figure 8-28. When you choose to alter the default values, the output might look like Figure 8-29.

![](img/931ae0131a3043a96531f0f62c6ccd8c_390_0.png)

Figure 8-28 Output of the Pizza program when the user accepts the default values

![](img/931ae0131a3043a96531f0f62c6ccd8c_390_1.png)

Figure 8-29 Output of the Pizza program when the user rejects the default values

## USING CONSTRUCTOR PARAMETERS

In the following set of steps, you write a main() function that instantiates several objects of the Pizza class that you defined earlier. You also create objects that use all, some, and none of the constructor default values.

- 1. Open the Pizza.cpp file if it is not still open. Immediately save the file as Pizza2.cpp in your Chapter08 folder.

- 2. Delete the main() function in the Pizza2 file, and replace it with the following main() function that declares four Pizza objects. Declare a standard Pizza that uses all three constructor default values. Declare three other Pizza objects that use two, one, and no default values, respectively.

```cpp
int main()
{
    Pizza stdPizza;
    Pizza special("pineapple");
    Pizza deluxeSpecial("sausage", 16);
    Pizza veryDeluxeSpecial("lobster", 20, 17.99);
}
```

- 3. Add statements to display each Pizza, then add a closing curly brace for the main() function.

```cpp
cout << "The standard pizza is: ";
stdPizza.displayValues();
cout << "Today's special is: ";
special.displayValues();
cout << "The deluxe special is: ";
deluxeSpecial.displayValues();
cout << "And the very deluxe special is: ";
veryDeluxeSpecial.displayValues();
}
```

- 4. Save the program again, then compile and run it. The output looks like Figure 8-30, and shows that each Pizza object uses any arguments passed to it upon construction. The output also shows that each Pizza object uses default values for any arguments not passed.

![](img/931ae0131a3043a96531f0f62c6ccd8c_391_0.png)

Figure 8-30 Output of the Pizza2 program

## UNDERSTANDING COMPOSITION

In the next steps, you will take advantage of existing Name and CreditData classes to build a Customer class that contains objects of Name and CreditData type.

- 1. Open a new file in your C++ editor and type the following:

```cpp
#include <iostream>
#include <string>
using namespace std;
```

- 2. Open the Name.cpp file in the Chapter08 folder of the data files provided with your book. Figure 8-31 shows the contents. Copy the class and paste it into your newly started file. The file contains a Name class that has three private fields that hold a first, middle, and last name. The constructor requires values for all three fields. A displayFullName() function displays the Name values.

```cpp
class Name
{
   private:
      string first;
      string middle;
      string last;
   public:
      Name(string, string, string);
      void displayFullName();
};
Name::Name(string first, string middle, string last)
{
   this->first = first;
   this->middle = middle;
   this->last = last;
}
void Name::displayFullName()
{
   cout << first << " " << middle <<
      " " << last << endl;
}
```

Figure 8-31 The Name class

- 3. Open the CreditData.cpp file in your Chapter08 folder. Figure 8-32 shows the contents. Paste the CreditData class into your editor below the Name class. The CreditData class holds private fields for a current balance and a maximum balance. The constructor has been created to assign a current balance argument to the currentBalance field, and to assign a maximum balance to the maxBalance field only if the maximum balance is not less than the current balance. If the maximum balance is less than the current balance, then the maximum balance is increased to be equal to the current balance. The displayCreditData() function displays the field values as well as the difference between the maximum balance and the current balance.

```cpp
class CreditData
{
private:
    double currentBalance;
    double maxBalance;
public:
    CreditData(double, double = 0);
    void displayCreditData();
};
CreditData::CreditData(double currBal, double maxBal)
{
    currentBalance = currBal;
    if(maxBal < currBal)
        maxBalance = currBal;
    else
        maxBalance = maxBal;
}
void CreditData::displayCreditData()
{
    double creditLeft = maxBalance - currentBalance;
    cout << "Current balance: $" << currentBalance <<
    "\nMaximum balance: $" << maxBalance <<
    "\nCredit left: $" << creditLeft << endl;
}
```

Figure 8-32 The CreditData class

- 4. Next, you will create a Customer class that uses the pre-existing classes. Enter the class as follows, so it contains a name, some credit data, and a phone number. Include a prototype for the class constructor and a function that displays Customer data.

```cpp
class Customer
{
private:
    Name name;
    CreditData credit;
    string phoneNumber;
public:
    Customer(string, string, string,
             double, double, string);
    void showCustomer();
};
```

- 5. Enter the constructor as follows. Most of the work is done in the constructor header. The first, middle, and last names are passed to the object-member name, and the balance and maximum are passed to the object-member credit. A single statement in the constructor body assigns the phone number argument.
