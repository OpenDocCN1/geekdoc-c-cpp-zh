
This program simulates the stack. This stack will consist of characters and the size is declared as 100. The two operations push and pop are required to use a stack. These are not keywords, but we implement them by user defined functions. push is achieved through calling the function void push(char ele) as declared in the main function. Similarly retrieving is achieved through the function char pop() as declared in the main function. Every push statement pushes or writes a character to the stack. In this program, the characters x, y, z are pushed on to the stack, one after another.

Now, let us look at the push function. This function checks whether the top is greater than or equal to FULL i.e. 100. If the stack is full, then the message stack full will appear. If not, the character will be stored on top and the top is incremented. In this program we had initially declared top to be zero. The top always points to an empty location on top of the list. Therefore, after pushing x, top is incremented to one and after writing z, it will point to three.

The next statement pops from top of stack by invoking the pop function. It first decrements top, reducing it from three to two, and if it is less than zero, then the message "stack empty" will appear. In this program, since top decrements to two, it will return the value stored on top i.e. z. The main function will print z and then it again calls pop. Therefore, y will be returned and printed, before x is finally printed and returned. Therefore, while popping, the Last In is First Out. It is important to check stack full before pushing, as well as to check stack empty after decrements. It may be observed that a data item is added and deleted at the same time. We may also see that the items are not physically deleted. We get the illusion the item is deleted because of the movement of top of stack.

Note that a stack can be implemented using linked list, in which case it is called linked stack. In that case the memory requirement will be appropriate.

## QUEUE

Queue is also a list. Here, the data items are added at one end and removed from the other end. It adopts the First In First Out (FIFO) methodology for storage and retrieval. Queues are used extensively in operating systems to keep track of users waiting for resources such as CPU, printing etc. Fig. 18.2 illustrates the concept of a queue.

![](img/87f4be1ee3faa964aa0d76e3921b5da8_354_0.png)

In the following lines, we will discuss queues. Example E18x2 simulates a queue. A queue is also an array of specific size. In the program, right and left are declared as integers, and queue is declared as an array of characters.

```
/*Example E18x2*/
/*simulates queue*/
#include <stdio.h>
#define FULL 100
int right=FULL-1, left=FULL-1;
char queue[FULL];/*size of queue =100*/
int main()
{
    char alpha;
    void writeq(char ele);
    char readq();
    writeq('x'); /* x is written*/
    writeq('y');
    writeq('z');
    alpha=readq(); /*x will be read first*/
    printf("the first character read is= %c\n", alpha);
    alpha=readq();
    printf("the second character read is= %c\n", alpha);
    alpha=readq();
    printf("the third character read is= %c\n", alpha);
}
void writeq(char ch)
{
    if (left < 0)
    {
        printf("queue full\n");
    }
    else
    {
        queue[left--] = ch;
    }
}
char readq()
{
    if(right==left)
    {
        printf("queue empty\n");
        return;
    }
    else
        return(queue[right--]);
}
```

> Result of program
> the first character read is= x
> the second character read is= y
> the third character read is= z

In addition, writeq and readq have also been declared as functions in the main function. Initially the integers right and left are assigned the value of 99. When writeq is called, left is checked for its value and if it is less than zero, an error message queue full is printed. When it is called for the first time, left will be equal to 99 and hence, the character ch passed will be written to array queue[99] and then left is decremented to 98. Therefore, after three write operations, x will be stored in index 99, y at 98 and z at 97 and left will have the value 96.

When we invoke readq for the first time, right is 99 and left is 96 and hence value queue[99] will be fetched before right is decremented. Therefore, the character x will be read and then printed. Now, right will have the value 98, and hence y will be fetched in the next read and so on. Thus, the first character written, is read first. When 100 characters have been stored in the array, left will be minus 1. Similarly, when all the 100 characters have been read, right also will be minus 1. Initially, both left and right were 99 and hence the queue was empty.

We have seen two types of storage mechanisms. However, we have to initially declare an array of fixed size to simulate a stack as well as queue. In this case, the memory of 100 bytes will be blocked whenever the program is running. The program cannot handle more than 100 data elements. Thus these methods are not flexible at all. This can be overcome by using linked lists.

## LINKED LIST

In the above examples, we have been allocating space for arrays. If an array is not filled, then memory will be locked up. This may cause problems, while programming applications for regular use. Memory is expensive, and therefore, there is a way out of the problem. The method of list representation by using memory space economically is called linked list.

Efficient storage is achieved through linked lists. A list is nothing but a sequence of objects, chained together. A number of objects with common characteristics are organized as a list. Here one can traverse from one object to another, just like we scan through a list containing students’ names in the Attendance Register. The group of data or objects can be of the following types:

- Integer
- Float
- Character
- String
- Structure

Therefore, a list contains objects of the same type and is a homogenous entity. Each array is a list.

## OPERATIONS ON LINKED LISTS

The following operations are carried out on lists:

- (a) Reading or editing individual objects in the list.
- (b) Reading or writing objects in both forward or reverse directions or both.
- (c) Adding or deleting objects at either end or both ends of the list.
- (d) Inserting or deleting objects at chosen points in the list.
- (e) Searching for an object in the list and coming out with an answer as to whether the item is there in the list or not.
- (f) Arranging the list in ascending order or descending order.

## Creation of a Node in Linked List

Linked list calls for the dynamic allocation of memory space for data, and is more suitable for records created in the form of structures. Example E18x3 demonstrates the creation of a node in a linked list.

```
/* Example E18x3*/
/*creates one node in linked list*/
#include <stdio.h>
#include <string.h>
#include <malloc.h>
typedef struct
{
 char item[10];
 float price;
 struct list *next;
}list;
int main()
{
 list *first;
 first=calloc(1, sizeof(list));
 strcpy(first->item,"tamarind");
 first->price=6.0;
 first->next=0;
 printf("item name : %s\n", first->item);
 printf("price : %f\n", first->price);
 printf("pointer to next record: %d", first->next);
}
```

### Result of program

```
item name : tamarind
price : 6.000000
pointer to next record: 0
```

A node is nothing but a record or a structure. The structure list has been defined as a user defined data type using the typedef statement. One can have as many data types as required in the structure. In this example, there are only two data types, namely item and price. The third element in the structure is of type structure list itself as given below:
struct list *next;

The next is a pointer to the structure list. Therefore, when we want to construct a linked list, the structure should contain the same data type as one of the items. In the main function, first is a pointer to the structure list. Then, the memory space for first is allocated using calloc. Thus, the space for storing only one structure is created during run time. Thereafter, the values are assigned to the item, price and next. Here, the first->next is assigned the value of zero. Therefore, this list will contain only one node. We will be using malloc.h in all the linked list programs, since we are calling the calloc function. The print statement confirms the creation of one node as a linked list. Note carefully the following points:

- The data item has to be stored in the form of a structure to accommodate a field for pointing to the next item.
- One need not try to estimate the number of items required to be stored in advance. By using dynamic allocation of memory, the required space is allocated at run time.
- Data storage is organized in the form of records or structures.
- Pointers are handy for this purpose.
