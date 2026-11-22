```
int main(void)
{
 integer a, b(15), c(b);
 cout << "Member data of a = " ;
 a.display();
 cout << "Member data of b = " ;
 b.display();
 cout << "Member data of c = " ;
 c.display();
 return 0;
}
```

# Input-Output:

Member data of a = 10
Member data of b = 15
Member data of c = 15

# Explanation

In Program 14.7, the objects a, b and c are initialized with the help of default constructor, parameterized constructor and copy constructor respectively. The member data of the object a is displayed to be 10. The member data of both b and c are displayed to be 15. Note that the object c is a duplicate of b.

# Program 14.8 To Illustrate Multiple Constructors

```
#include <iostream.h>
class measure
{
private:
 int feet;
 float inches;
public:
 measure()
 {
 feet = 5;
 inches = 5.25;
 }
 measure(int f, float i)
 {
 feet = f;
 inches = i;
 }
 measure(measure& m)
 {
 feet = m.feet;
 inches = m.inches;
 }
 void display()
```