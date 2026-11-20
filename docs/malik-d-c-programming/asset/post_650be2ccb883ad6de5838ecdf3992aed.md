
in Line 2 terminates. From Figure 17-22, it follows that a pointer to each node in the linked list is saved in the stack. The top element of the stack contains a pointer to the last node in the list, and so on. Let us now execute the following statements:

```
while (!stack.isEmptyStack()) {
    current = stack.top();
    stack.pop();
    cout << current->info << " ";
}
```

The loop condition in Line 5 evaluates to true because the stack is nonempty. Therefore, the statements in Lines 6, 7, and 8 execute. After the statement in Line 6 executes, current points to the last node. The statement in Line 7 removes the top element of the stack (see Figure 17-23).

![](img/aa84ba351d82a9d82a66bc1df372151c_1264_0.png)

FIGURE 17-23 List and stack after the statements current = stack.top(); and stack.pop(); execute

The statement in Line 8 outputs current->info, which is 15. Next, the loop condition in Line 5 is evaluated. Because the loop condition evaluates to true, the statements in Lines 6, 7, and 8 execute. After the statements in Lines 6 and 7 execute, Figure 17-24 results.

![](img/aa84ba351d82a9d82a66bc1df372151c_1264_1.png)

FIGURE 17-24 List and stack after the statements current = stack.top(); and stack.pop(); execute

The statement in Line 8 outputs current->info, which is 10. Next, the loop condition in Line 5 is evaluated. Because the loop condition evaluates to true, the statements in Lines 6, 7, and 8 execute. After the statements in Lines 6 and 7 execute, Figure 17-25 results.

![](img/aa84ba351d82a9d82a66bc1df372151c_1265_0.png)

FIGURE 17-25 List and stack after the statements current = stack.top(); and stack.pop(); execute

The statement in Line 8 outputs current->info, which is 5. Next, the loop condition in Line 5 is evaluated. Because the loop condition evaluates to false, the while loop terminates. The while loop in Line 5 produces the following output:

```
15 10 5
```

## Queues

This section discusses another important data structure called a queue. The notion of a queue in computer science is the same as the notion of the queues to which you are accustomed in everyday life. There are queues of customers in a bank or in a grocery store and queues of cars waiting to pass through a tollbooth. Similarly, because a computer can send a print request faster than a printer can print, a queue of documents is often waiting to be printed at a printer. The general rule to process elements in a queue is that the customer at the front of the queue is served next, and when a new customer arrives, he or she stands at the end of the queue. That is, a queue is a First In First Out data structure.

Queues have numerous applications in computer science. Whenever a system is modeled on the First In First Out principle, queues are used. At the end of this section, we will discuss one of the most widely used applications of queues, computer simulation. First, however, we need to develop the tools necessary to implement a queue. The next few sections discuss how to design classes to implement queues as an ADT.

A queue is a set of elements of the same type in which the elements are added at one end, called the back or rear, and deleted from the other end, called the front. For example, consider a line of customers in a bank, wherein the customers are waiting to withdraw/ deposit money or to conduct some other business. Each new customer gets in the line at the rear. Whenever a teller is ready for a new customer, the customer at the front of the line is served.

The rear of the queue is accessed whenever a new element is added to the queue, and the front of the queue is accessed whenever an element is deleted from the queue. As in a stack, the middle elements of the queue are inaccessible, even if the queue elements are stored in an array.

**Queue:** A data structure in which the elements are added at one end, called the rear, and deleted from the other end, called the front; a First In First Out (FIFO) data structure.

## Queue Operations

From the definition of queues, we see that the two key operations are add and delete. We call the add operation `addQueue` and the delete operation `deleteQueue`. Because elements can be neither deleted from an empty queue nor added to a full queue, we need two more operations to successfully implement the `addQueue` and `deleteQueue` operations: `isEmptyQueue` (checks whether the queue is empty) and `isFullQueue` (checks whether a queue is full).

We also need an operation, `initializeQueue`, to initialize the queue to an empty state. Moreover, to retrieve the first and last elements of the queue, we include the operations `front` and `back`, as described in the following list. Some of the queue operations are:

- **initializeQueue**: Initializes the queue to an empty state.
- **isEmptyQueue**: Determines whether the queue is empty. If the queue is empty, it returns the value true; otherwise, it returns the value false.
- **isFullQueue**: Determines whether the queue is full. If the queue is full, it returns the value true; otherwise, it returns the value false.
- **front**: Returns the front, that is, the first element of the queue. Input to this operation consists of the queue. Prior to this operation, the queue must exist and must not be empty.
- **back**: Returns the last element of the queue. Input to this operation consists of the queue. Prior to this operation, the queue must exist and must not be empty.
- **addQueue**: Adds a new element to the rear of the queue. Input to this operation consists of the queue and the new element. Prior to this operation, the queue must exist and must not be full.
- **deleteQueue**: Removes the front element from the queue. Input to this consists of the queue. Prior to this operation, the queue must exist and must not be empty.

As in the case of a stack, a queue can be stored in an array or in a linked structure. We will consider both implementations. Because elements are added at one end and removed from the other end, we need two pointers to keep track of the front and rear of the queue, called `queueFront` and `queueRear`.

The following abstract class queueADT defines these operations as an ADT:

```
template <class Type>
class queueADT
{
public:
    virtual bool isEmptyQueue() const = 0;
    //Function to determine whether the queue is empty.
    //Postcondition: Returns true if the queue is empty,
    //               otherwise returns false.
    //

    virtual bool isFullQueue() const = 0;
    //Function to determine whether the queue is full.
    //Postcondition: Returns true if the queue is full,
    //               otherwise returns false.
    //

    virtual void initializeQueue() = 0;
    //Function to initialize the queue to an empty state.
    //Postcondition: The queue is empty.

    virtual Type front() const = 0;
    //Function to return the first element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: If the queue is empty, the program
    //               terminates; otherwise, the first
    //               element of the queue is returned.
    //

    virtual Type back() const = 0;
    //Function to return the last element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: If the queue is empty, the program
    //               terminates; otherwise, the last
    //               element of the queue is returned.
    //

    virtual void addQueue(const Type& queueElement) = 0;
    //Function to add queueElement to the queue.
    //Precondition: The queue exists and is not full.
    //Postcondition: The queue is changed and queueElement
    //               is added to the queue.
    //

    virtual void deleteQueue() = 0;
    //Function to remove the first element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: The queue is changed and the first
    //               element is removed from the queue.
    //
};

```

We leave it as an exercise for you to draw the UML class diagram of the class queueADT.
