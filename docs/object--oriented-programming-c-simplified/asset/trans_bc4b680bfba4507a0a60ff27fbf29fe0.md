

```cpp
cin >> value;
}
}
//function definition display()
void doubly_class :: display()
{
    cout << "\n\nTraversing in the forward direction \n\n";
    doubly *move=start;
    do
    {
        move=move->front;
        cout << move->data << "<->";
    }
    while(move->front);
    cout << "\nNULL";
    cout << "\n\nTraversing in the back direction \n\n";
    do
    {
        cout << move->data << "<->";
        move=move->back;
    }
    while(move->back);
    cout << "\nNULL";
}
void main()
{
    doubly_class d_list; //creation of an object for
                         doubly_class
    d_list.create();
    d_list.display();
}
```

```
Enter the data terminated by negative number
20 30 10 40 60 50 -90
Traversing in the forward direction :
20<->30<->10<->40<->60<->50<->NULL
Traversing in the back direction :
50<->60<->40<->10<->30<->20<->NULL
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
    while(value >= 0)
    {
        new_node->front=new doubly;
        new_node->front->back=new_node;
        new_node=new_node->front;
        new_node->data=value;
        new_node->front=NULL;
        cin >> value;
    }
}

void doubly_class ::display()
{
    cout << "\n\nTraversing in the forward direction :\n\n";
    doubly *move=start;
    do
    {
        move=move->front;
        cout << move->data << " <-> ";
    }
    while(move->front);
    cout << "\nNULL";
    cout << "\n\nTraversing in the back direction :\n\n";
    do
    {
        cout << move->data << " <-> ";
        move=move->back;
    }
    while(move->back);
    cout << "\nNULL";
}

void main()
{
    int value;
    doubly_class list;
    list.create();
    cout << "\nBefore any operation :";
    list.display();
    cout << "\n\nEnter the data value of the first node :";
    cin >> value;
    list.insert_first(value);
    cout << "\nAfter inserting operation ";
    list.display ();
}

```
Enter the data terminated by negative number :
10 20 30 40 50 60 70 -3
Before any operation :
Traversing in the forward direction :
10<->20<->30<->40<->50<->60<->70<->NULL
Traversing in the back direction :
70<->60<->50<->40<->30<->20<->10<->NULL
Enter the data value of the first node:99
After inserting operation :
Traversing in the forward direction :
99<->10<->20<->30<->40<->50<->60<->70<->NULL
Traversing in the back direction :
70<->60<->50<->40<->30<->20<->10<->99<->NULL
```

![](img/c847567204fa5bd1eb37c1263c328704_724_0.png)

图 15.19. 程序输出屏幕。

```cpp
/**PROGRAM :TO INSERT A NODE AT THE END OF A DOUBLY LINKED LIST */
#include <iostream.h>
struct doubly
{
    int data;
    doubly* back;
    doubly* front;
};
class doubly_class
{
    private :
    doubly* start;
    public :
    doubly_class ()
    {
        start= new doubly;
        start->front =NULL;
        start->back =NULL;
        start->data =-1;
    }
    void create ( );
    void insert_end(int);
    void display( );
};
void doubly_class ::create( )
{
    int value;
    doubly* new_node= new doubly;
    new_node = start;
    cout << "\nEnter the data terminated by negative\n number \n";
    cin >> value;
    while(value >= 0)
    {
        new_node->front= new doubly;
        new_node->front->back = new_node;
        new_node= new_node->front;
        new_node->data = value;
        new_node->front = NULL;
        cin >> value;
    }
}
void doubly_class ::insert_end(int data)
{
    doubly* temp = new doubly;
    temp->data = data;
    doubly* move = start;
    while(move->front)
        move = move->front;
    temp->front = NULL;
    temp->back = move;
    move->front = temp;
}
void doubly_class ::display()
{
    cout << "\n\nTraversing in the forward direction :\n\n";
    doubly* move = start;
    do
    {
        move = move->front;
        cout << move->data << "<->";
    }
    while(move->front);
    cout << "NULL";
    cout << "\n\nTraversing in the back direction :\n\n";
    do
    {
        cout << move->data << "<->";
        move = move->back;
    }
    while(move->back != NULL);
    cout << "NULL";
}
void main()
{
    int value;
    doubly_class list;
    list.create();
    cout << "\nBefore any operation";
    list.display();
    cout << "\nEnter the data value of the last node : -";
    cin >> value;
    list.insert_end(value);
    cout << "\nAfter insertion operation";
    list.display();
}

```
Enter the data terminated by negative number :
10 20 30 40 50 60 70 80 -3
Before any operation
Traversing in the forward direction :
10<->20<->30<->40<->50<->60<->70<->80<->NULL
Traversing in the back direction :
80<->70<->60<->50<->40<->30<->20<->10<->NULL
Enter the data value of the last node : 145
After insertion operation
Traversing in the forward direction :
10<->20<->30<->40<->50<->60<->70<->80<->145<->NULL
Traversing in the back direction :
145<->80<->70<->60<->50<->40<->30<->20<->10<->NULL
```

![](img/c847567204fa5bd1eb37c1263c328704_727_0.png)

图 15.20. 程序输出屏幕。

```cpp
/*PROGRAM : TO INSERT A NODE AT THE DESIRED POSITION IN A DOUBLY LINKED LIST */
#include <iostream.h>
#include <process.h>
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
 cout << "\nEnter the data terminated by negative number\n";
 cin >> value;
 while(value >= 0)
 {
 new_node->front =new doubly;
 new_node->front->back = new_node;
 new_node = new_node->front;
 new_node->data = value;
 new_node->front = NULL;
 total += 1;
 cin >> value;
 }
}
//function definition insert()
void doubly_class :: insert()
{
int data,position;
cout << "\nEnter the data value of the node to be inserted ";
cin >> data;

cout << "Enter the position where node is to be inserted ";
cin >> position;
if(position < 0 || position > total + 1)
{
cout << "\nInvalid position inputted";
exit(1);
}

doubly *temp = new doubly;
temp->data = data;
if(position == 1)
{
temp->front = start->front;
temp->back = start;
if(temp->front)
start->front->back = temp;
start->front = temp;
}
else
{
int steps = 1;
doubly *move = start->front;
while(steps < position - 1)
{
move = move->front;
steps++;
}
temp->front = move->front;
temp->back = move;
if(temp->front)
move->front->back = temp;
move->front = temp;
}
total++;
}
//function definition display()
void doubly_class :: display()
{
cout << "\nTotal number of nodes : " << total;
cout << "\nTraversing in the forward direction \n\n";
doubly* move = start;
do
{
move = move->front;
cout << move->data << " <-> ";
}
while(move->front);
cout << "\nNULL";
cout << "\n\nTraversing in the back direction \n\n";
do
{
cout << move->data << " <-> ";
move = move->back;
}
while(move->back != NULL);
cout << "\nNULL";
}
void main()
{
int value;
doubly_class list;
list.create ( );
cout << "\nBefore any operation :";
list.display ( );
```

