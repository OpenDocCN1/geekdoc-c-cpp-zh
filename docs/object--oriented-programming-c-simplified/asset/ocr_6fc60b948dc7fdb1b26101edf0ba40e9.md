EXPLANATION : Static member function must be declared and defined inside the class. They cannot be defined outside the class so the error.

Experiment-4 : Programs to create singly and doubly linked lists and perform insertion and deletion Operations. Using self referential classes, new and delete operators.

```
/*PROGRAM : TO CREATE AND DISPLAY A LINKED LIST */
#include <iostream.h>
struct node
{
    int data;
    node*next;
};
class link_list
{
    private :
    node*start;
    public :
    link_list() //constructor
    {
        start=NULL; //initially the list has no node
    }
    void add_data(int i)
    {
        node* new_link=new node; //create a new node;
        new_link->data = i;
        new_link->next=start; //make new node to point to the first node
        start=new_link; //make new node as the first node in the list
    }
    void display(); //function prototype
};
//function definition display()
void link_list :: display()
{
    node*move = start;
    node*temp;
    while(move)
    {
        cout << move->data << " >> "; //display the data
        temp = move;
        move=move->next; //move to next node
    }
}
```