```
/*PROGRAM : TO INSERT A NODE AT THE DESIRED POSITION IN A DOUBLY LINKED LIST */
#include < iostream.h >
#include < process.h >
struct doubly
{
 int data;
 doubly * back;
 doubly * front;
};
class doubly_class
{
 private :
 doubly * start;
 int total;
 public :
 doubly_class( )
 {
 start=new doubly;
 start->front =NULL;
 start->back =NULL;
 start->data =-1;
 }
 void create( );
 void insert( );
 void display( );
};
//function definition create( )
void doubly_class :: create( )
{
 int value;
 total =0;
 doubly *new_node=new doubly;
 new_node=start;
 cout << "\nEnter the data terminated by negative
 numbern",
 cin >> value;
 while(value> =0)
 {
 new_node->front =new doubly;
```