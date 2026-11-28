```
7.23 Other prices and sizes could be used.
Pizza myPizza;
myPizza.setPrice(12.99);
myPizza.setSize(14);
cout << "Price per square inch $" << myPizza.costPerSqIn();
```

7.24 The BasePay class declaration would reside in Basepay.h
The BasePay member function definitions would reside in Basepay.cpp
The Overtime class declaration would reside in Overtime.h
The Overtime member function declarations would reside in Overtime.cpp

7.25 Basepay.h and Overtime.h

```
7.26 struct Student
{ int   id,
      entryYear;
      double gpa;
};
Student s1(1234, 2008, 3.41);
Student s2(5678, 2010);
```

```
7.27 struct Account
{ string acctNum;
      double acctBal,
             intRate,
             avgBal;

      Account(string num, double bal, double rate, double avg)
      { acctNum = num; acctBal = bal;
        intRate = rate; avgBal = avg;
      }
};
Account savings("ACZ42137", 4512.59, .04, 4217.07);
```

```
7.28 #include <iostream>
#include <string>
using namespace std;

struct MovieInfo
{ string name,
             director;
      int    year;
};

int main()
{ MovieInfo movie;

      cout << "Enter the following information about your "
           << " favorite movie.\n" << "Name: ";
      getline(cin, movie.name);
```