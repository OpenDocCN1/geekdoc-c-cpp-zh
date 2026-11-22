```
//function definition remove()
void link_list :: remove(int position)
{
    node* move = start;
    int steps = 1;
    while(steps < position - 1)
    {
        move = move -> next;
        steps++;
    }
    if(position == 1) //if to be inserted at the first
        place
    {
        node* temp = start;
        start = start -> next;
        delete(temp);
    }
    else
    {
        node* temp = move -> next;
        move -> next = move -> next -> next;
        delete(temp);
    }
}
void main()
{
    int value, data, choice, number, total = 0;
    link_list link;
    cout << "Enter the element of the list terminated by
        negative number \n";
    cin >> value;
    do
    {
        link.create(value);
        total++; //increment with every node inserted
        cin >> value;
    }
    while(value > -0);
    cout << "\nThe list before any operation is performed
        (LIFO) \n";
    link.display(0);
}
```