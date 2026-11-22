```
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
        move->move->front;
        cout << move->data << "<->";
    }
    while(move->front);
    cout << "\nNULL";
    cout << "\n\nTraversing in the back direction \n\n";
    do
    {
        cout << move->data << "<->";
        move->move->back;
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

# OUTPUT :

Enter the data terminated by negative number
20 30 10 40 60 50 -90
Traversing in the forward direction :
20<->30<->10<->40<->60<->50<->NULL
Traversing in the back direction :
50<->60<->40<->10<->30<->20<->NULL