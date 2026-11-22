```
```cpp
/*PROGRAM : TO INSERT A NODE AT FIRST PLACE IN A DOUBLY LINKED LIST */
#include <iostream.h>
struct doubly
{
    int data;
    doubly *back;
    doubly *front;
};
class doubly_class
{
    private :
        doubly *start;
    public :
        doubly_class ()
        {
            start=new doubly;
            start->front=NULL;
            start->back=NULL;
            start->data=-1;
        }
        void create ();
        void insert_first(int data)
        {
            doubly *temp = new doubly;
            temp->data=data;
            temp->front=start->front;
            start->front->back=temp;
            temp->back=start;
            start->front=temp;
        }
        void display ();
};
void doubly_class ::create()
{
    int value;
    doubly *new_node=new doubly;
    new_node=start;
    cout<<"Enter the data terminated by negative\n    number \n";
    cin>>value;
```
```