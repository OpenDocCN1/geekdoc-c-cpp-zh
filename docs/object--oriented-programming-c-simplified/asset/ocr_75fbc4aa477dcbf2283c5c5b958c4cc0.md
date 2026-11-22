```
/*PROG 9.3 DEMO OF SINGLE LEVEL INHERITANCE VER 3*/

#include <iostream.h>
#include <conio.h>
class super
{
 int sup_a;
 public :
 void sup_input(int x)
 {
 sup_a=x;
 }
 void sup_show( )
 {
 cout<<"sup_a="<<sup_a<<endl;
 }
};
class sub :public super
{
};
void main( )
{
 int i ;
 clrscr( );
 sub o1;
 cout<<"Enter a data member for class super : =";
 cin>>i;
 o1.sup_input(i);
 o1.sup_show( );
 getch( );
}
```

OUTPUT :
Enter a data member for class super : = 1345
sup_a-1345

**EXPLANATION :** The class super contains one private data member sup_a and two public member function sup_input and sup_show which takes input and assign to sup_a and display the value of show respectively. When this class sub in public mode only the public data members are copied and they become public in derived class too as explained earlier. But remember private data members are never inherited so sup_a is not copied to class sub. In the main we call the two function sup_input and sup_show through an object of class sub.