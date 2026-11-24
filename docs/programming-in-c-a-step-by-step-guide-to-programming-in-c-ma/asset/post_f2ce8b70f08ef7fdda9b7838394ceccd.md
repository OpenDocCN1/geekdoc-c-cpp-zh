
```c
temp1=temp1->link;
temp->link = temp1->link;
temp1->link = temp;
}
}

void delete(struct node **front, struct node **rear, int *value, int *priority) {
struct node *temp;
if((*front == *rear) && (*rear == NULL))
{

printf("The queue is empty cannot delete Error\n");
exit(0);
}

*value = (*front)->data;
*priority = (*front)->priority;
temp = *front;
*front = (*front)->link;
if(*rear == temp)
*rear = (*rear)->link;
free(temp);
}


void main()
{
struct node *front=NULL,*rear = NULL;
int n,value, priority;
do
{
do
{
printf("Enter the element to be inserted and its priority\n");
scanf("%d %d",&value,&priority);
insert(&front,&rear,value,priority);
printf("Enter 1 to continue\n");
scanf("%d",&n);
} while(n == 1);
printf("Enter 1 to delete an element\n");
scanf("%d",&n);
while( n == 1)
{
delete(&front,&rear,&value,&priority);

printf("The value deleted is %d and its priority is %d\n",value,priority);
printf("Enter 1 to delete an element\n");
scanf("%d",&n);
}
printf("Enter 1 to delete an element\n");
scanf("%d",&n);
} while( n == 1);
}
```

## Self Assessment Questions

- 6. Queue is also called a ________ data structure.
- 7. In a linked implementation of a queue, the newly added element is the front element. (True/False)
- 8. An application of a ________ queue is in the implementation of priority queues required to be maintained by the scheduler of an operating system.

## 14.6 Summary

The most important aspect of program development is finding a good representation of the data manipulated by that program. The stack and the queue are examples of ADTs commonly used in computer programming. A stack is basically a list with insertions and deletions permitted from only one end, called the stack-top, so it is a data structure that exhibits the LIFO property. One of the important applications of a stack is in the implementation of recursion in the programming language. A queue is also a list with insertions permitted from one end, called rear, and deletions permitted from the other end, called front. So it is a data structure that exhibits the FIFO property. When the size of the stack/queue is known beforehand, the array implementation can be used and is more efficient.

When the size of the stack/queue is not known beforehand, then the linked representation is used. It provides more flexibility. A circular queue is a queue in which the element next to the last element is the first element.

## 14.7 Terminal Questions

1. Convert the following infix expression into postfix:
   a/b-c+d*e-a*c
2. Convert the following infix expression into prefix:
   a*(b+c)/d-g
3. Write an expression to point the front pointer in a circular queue to the next position?
4. State true or false:
   - Stack is used in recursive programs.
5. The runtime memory allocation is also called ____.

## 14.8 Answers to Self Assessment Questions

- 1. Bitmaped
- 2. Dynamic
- 3. LIFO
- 4. (a) Stack cannot grow
- 5. True
- 6. FIFO
- 7. False
- 8. priority

## 14.9 Answers to Terminal Questions

- 1. ab/c-de*+ac*
- 2. -/*a+bcdg
- 3. *front = (*front + 1) % MAX;
- 4. True
- 5. Dynamic Memory Allocation.

## 14.10 Exercises

1. Write a C program to implement a stack of characters.
2. Write a C program to implement a double-ended queue, which is a queue in which insertions and deletions may be performed at either end. Use a linked representation.
3. Write a program to reverse a linked list.
4. Write a program to delete a node from a linked list.
5. Write a program to insert a node into after the given node in a linked list.
6. What is meant by postfix expression? Write a program to convert an infix expression into a postfix expression.
7. Write a program to evaluate a postfix expression.
8. Write a function to check whether a stack is full.
9. Write a function to check whether a queue is empty.
10. Why stack and queues are called Abstract Data Types? Explain.

## References:

- 1. E. Balagurusamy, “Programming with ANSI C”, Tata McGraw-Hill Publishers, New Delhi.
- 2. Byron S. Gottfried, Schaum’s Outline Series, “Theory and Problems of Programming with C”, Tata McGraw-Hill Publishers, New Delhi.
- 3. Stephen C. Kochan, “Programming in C”, CBS Publishers, Revised Edition, New Delhi.
- 4. Brian W. Kernighan and Dennis M. Ritchie, “The C Programming Language”, Second Edition, Prentice-Hall of India, New Delhi.
