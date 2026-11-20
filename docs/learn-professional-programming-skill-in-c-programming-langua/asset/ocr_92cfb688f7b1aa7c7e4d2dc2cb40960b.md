When we declare a vector container of unspecified size then we cannot insert elements to it using a simple assignment operator. To insert elements in an unspecified size vector container we must use its any member function either push_back() or assign() function.

# Program # 3

Write a program that inserts 10 elements in a vector container and after insertion delete the last five elements from it and display the remaining five elements on the screen.

# Program

```
#include<iostream>
#include<conio.h>
#include<vector>
using namespace std;
int main()
{
vector <int> v, //declare a vector of unspecified size
int i, element;
for(i = 0; i <= 9; i++)
{
cout<<"Enter element for index"<<"["<<i<<"]" = ";
cin>>element;
v.push_back(element);
}
//remove the last five elements from the vector
for(i = 0; i <= 5; i++)
v.pop_back();
//display the remaining five elements of the vector
for(i = 0; i <= v.size(); i++)
cout<<v[i]<<"\n";
getch();
return 0;
}
```