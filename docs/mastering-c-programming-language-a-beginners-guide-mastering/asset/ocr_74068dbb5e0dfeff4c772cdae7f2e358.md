# Objects/ New and Delete Operators

# Source Code:

```
#include <iostream>
using namespace std;

class Stud {
 int age;

public:
 // constructor initializes age
 Stud() : age(10) {}

 void getAge() {
 cout << "Age: " << age << endl;
 }
};

int main() {
// declare Student object
dynamically
Stud* ptr = new Stud();

// call getAge()
ptr->getAge();

// released ptr memory
delete ptr;

return 0;
}
```