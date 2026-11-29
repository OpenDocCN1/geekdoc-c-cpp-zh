# Program 3.2

```
```cpp
//To demonstrate class without function

#include<iostream>

using namespace std;

class Account {

public:

int number;

double balance;

};

int main() {

Account Vinay;

Vinay.number =001;

Vinay.balance =10001.00;

cout<<"Account number ="<<(Vinay.number);

cout<<"Balance ="<<(Vinay.balance);

}
```
```

Here, the class Account contains no function. We create object Vinay of type class Account in the main(). Similarly we assign values to its variables. Then we have two print statements (implemented using cout object) which means the printing is done by the main() function itself. We do not have to call any function to print. But we have to qualify the number as Vinay.number and balance as Vinay.balance. If we omit the qualifier then they will not be recognized. In their simple form without reference to any specific object, number and balance will be recognized only in class Account. We get the same result on execution of the program, as given below:

# Result of Program 3.2

Account number =1Balance =10001

Now, let us modify the program to create and display three account details. This is to reinforce the concept and prove that the above methodology works fine.