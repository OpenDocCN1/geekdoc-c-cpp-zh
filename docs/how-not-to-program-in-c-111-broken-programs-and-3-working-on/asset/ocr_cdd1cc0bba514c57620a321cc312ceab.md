```
inc_index(in_index);
}
// Return first element from the queue
int get(void)
{
    // Value to return
    int value = data[out_index];

    inc_index(out_index);
    return (value);
};

int main()
{
    // Queue to play around with
    queue a_queue(30);

    // Loop counter for playing with the queue
    int i;

    for (i = 0; i < 30; ++i)
        a_queue.put(i);

    // Create a new queue, same as the current one
    queue save_queue(20);
    save_queue = a_queue;

    std::cout << "Value is " <<
        a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    return (0);
}
```