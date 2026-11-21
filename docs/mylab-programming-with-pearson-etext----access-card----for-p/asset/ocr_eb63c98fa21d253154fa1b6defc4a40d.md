# DISPLAY 13.23 Implementation of the Queue Class (part 2 of 3)

```
Queue::Queue()
<The definition of the destructor is Self-Test Exercise 13.>

//Uses cstddef:
bool Queue::empty() const
{
    return (back == NULL); //front == NULL would also work
}

//Uses cstddef:
void Queue::add(char item)
{
    if (empty())
    {
        front = new QueueNode;
        front->data = item;
        front->link = NULL;
        back = front;
    }
    else
    {
        QueueNodePtr temp_ptr;
        temp_ptr = new QueueNode;
        temp_ptr->data = item;
        temp_ptr->link = NULL;
        back->link = temp_ptr;
        back = temp_ptr;
    }
}

//Uses cstdlib and iostream:
char Queue::remove()
{
    if (empty())
    {
        cout << "Error: Removing an item from an empty queue.\n";
        exit(1);
    }

    char result = front->data;
    QueueNodePtr discard;
    discard = front;
    front = front->link;
```