```
while(value > -0)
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
```