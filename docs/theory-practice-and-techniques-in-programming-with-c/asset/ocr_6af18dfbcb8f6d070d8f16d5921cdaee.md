But the data members have to be declared public. The program is given below:

# *Program 3.3*

```
```cpp
//To demonstrate creation of three objects
#include<iostream>

using namespace std;

class Account {

public:

int number;

double balance;

public:

void display() {

cout<<"Account number ="<<number<<"\t";

cout<<"Balance ="<<balance<<"\n";

}

};

int main() {

Account Vinay; //creation of object Vinay

Vinay.number =001; //Assigning value to
number

Vinay.balance =10001.00; //Assigning value to balance

Vinay.display(); //printing account number and balance

Account Mani; //creation of object Mani

Mani.number =002; //Assigning value to number

Mani.balance =2467.45; //Assigning value to balance

Mani.display(); //printing number and balance
```
```

# THEORY