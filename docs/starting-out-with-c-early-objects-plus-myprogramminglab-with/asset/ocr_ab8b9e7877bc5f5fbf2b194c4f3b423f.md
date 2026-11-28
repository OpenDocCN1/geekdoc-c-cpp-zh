# Program 13-12 (continued)

```
strcpy(person.phone, input_c_str());
people.write(reinterpret_cast<char *>(&person),
sizeof(person));
cout << "Do you want to enter another record? ";
cin >> response;
cin.ignore();
} while (toupper(response) == 'Y');
// Close file
people.close();
return 0;
}
```

# Program Screen Output with Example Input Shown in Bold

Enter person information:
Name: Charlie Baxter[Enter]
Age: 42[Enter]
Address line 1: 67 Kennedy Blvd.[Enter]
Address line 2: Perth, SC 38754[Enter]
Phone: (803)555-1234[Enter]
Do you want to enter another record? Y[Enter]
Enter person information:
Name: Merideth Murney[Enter]
Age: 22[Enter]
Address line 1: 487 Lindsay Lane[Enter]
Address line 2: Hazelwood, NC 28737[Enter]
Phone: (704)453-9999[Enter]
Do you want to enter another record? N[Enter]

# Program 13-13

```
// This program demonstrates the use of a structure
// variable to read a record of information from a file.
#include <iostream>
#include <fstream>
using namespace std;
const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;
struct Info
{
   char name[NAME_SIZE];
   int age;
   char address1[ADDR_SIZE];
   char address2[ADDR_SIZE];
   char phone[PHONE_SIZE];
};
int main()
{
```