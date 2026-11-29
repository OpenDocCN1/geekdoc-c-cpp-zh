
## Function Calls and Stack

A stack is used by programming languages for implementing function calls. Let us see how this is done with the help of a sample program.

```c
/* Program 90 */
main()
{
    display();
    show();
    puts ("a");
}
```

```c
display()
{
    puts ("inside show");
}
```

Let us see how this program gets executed. On being run it is loaded in its entirety into memory. Let us assume that the two functions display() and show() are stored from memory location 1000 and 2000 respectively. While executing any program the computer stores the address of the next instruction to get executed in registers CS (code segment) and IP (instruction pointer). The CS register holds the segment address, whereas IP holds the offset address. Thus when the execution of main() begins and the call to the function display() is encountered, CS:IP would hold the address 510 (refer Figure 7.6). Being a called function the control should now reach display(). However, if it were to go directly to display() to execute the function it would not know where to return after executing the function. That's where the stack comes in. The computer first pushes the address of the next executable instruction (in our case 510) on the stack and then only transfers the control to the function display(). While executing statement in display() CS:IP would contain the address of the next executable instruction within the function. Once all instructions in the function display() have been executed the control returns back to main(). But where in main()? At the next instruction from where display() was called. That is at location number 510. But how would the computer know that the control should come back to 510 and not 515? Remember we earlier stored 510 on the stack? This value is now popped from the stack into CS:IP. Thus the control comes back to address 510 after executing the function display(). Exactly similar procedure takes place when the function show() is called. The entire process is shown in Figure 7.6.

![](img/6577173eed0a4e69b21775a979fdd704_244_0.png)

### Figure 7.6

Let us now confirm this with the help of a program. Here is the program...

```c
/* Program 91 */
/* to show the use of stack in function calls */
#include "dos.h"

unsigned int far *ptr;
void (*p)(void);
void f1(void);
void f2(void);

main()
{
	clrscr();
	f1();
	f2();
	printf("\nback to main...");
	exit(1);
}

void f1(void)
{
	ptr = (unsigned int far *) MK_FP(_SS, _SP + 2);
	printf("\n%x", *ptr);
	p = (void (*)()) MK_FP(_CS, *ptr);
	(*p)();
	printf("\nI am f1() function");
}

void f2(void)
{
	printf("\nI am f2() function");
}
```

In main() we have called two functions f1() and f2(). Before control is transferred to f1() the address of instruction following the call to f1() would be pushed on to the stack. In our case the address of the instruction where f2() is called is saved on the stack. On saving this address on the stack, the stack pointer (SP) register would be decremented by 2. Note that SP always points to the top of stack. Whenever a function is called, to facilitate referencing of arguments of a function the C compiler pushes the value of the BP (Base Pointer) register to the stack. Hence the stack pointer (SP) would once again be decremented by 2.

We have used the macro MK_FP to construct a far pointer from the segment address (_SS) and offset address (_SP+2). This far pointer would point to the location in the stack where address of f2() is stored. This address can be retrieved through the expression *ptr. This retrieved address would be an offset address. This is then combined with the code segment address (stored in _CS) to create a far pointer. Finally, using this far pointer the function f2() is called.

## Solved Problems

- [A] Attempt the following:

- (1) Suppose Fundu Parking Garage contains 10 parking lanes, each with a capacity to hold 10 cars at a time. As each car arrives/departs, the values A/D (representing arrival /departure) is entered along with the car registration number. If a car is departing the data should get updated. If a new car is arriving then on the screen a message should be displayed indicating suitable parking slot for the car. Cars arrive at the south end of the garage and leave from the north end. If a customer arrives to pick up a car that is not the northernmost, all cars to the north of the car are moved out, the car is driven out, and the other cars are restored in the same order that they were in originally. Whenever a car leaves, all cars to the south are moved forward so that at all times all the empty spaces are in the south part of the garage. Write a program that implements this parking system.

### Program

```c
/* a car garage simulation using de-queue (linked list implementation) */
#include "stdio.h"
#include "alloc.h"

#define TOP 1
#define BOT 2

struct node
{
    char plate [15] ;
    struct node *link ;
} *front[5], *rear[5] ;

char plate[15], temp[15] ;

int i;
void add_dq (struct node**, struct node**, int, char*);
char* del_dq (struct node**, struct node**, int);
void push (struct node**, char*);
char* pop (struct node**);

main()
{
    char ad;
    int s, lane = -1, min, lc;
    clrscr();
    while (1)
    {
        for (i = 0; i < 5; i++)
        {
            printf("lane %d: ", i);
            q_display(front[i]);
        }
        printf("\nArrival/Departure/Quit? (A/D/Q): ");
        ad = getch();
        if (ad == 'Q')
            exit(1);
        printf("\nEnter license plate num.");
        gets(plate);
        ad = toupper(ad);
        if (ad == 'A') /* arrival of car */
        {
            lane = -1; /* assume no lane is available */
            min = 10;
            for (i = 0; i < 5; i++)
            {
                s = count(front[i]);
                if (s < min)
                {
                    min = s;
                    lane = i;
                }
            }
            if (lane == -1)
                printf("\nNo room available");
            else
            {
                add_dq (&front[lane], &rear[lane], BOT, plate);
                printf("\npark car at lane %d slot %d\n", lane, s);
            }
        }
        else if (ad == 'D') /* departure of car */
        {
            for (i = 0; i < 5; i++)
            {
                s = search(front[i], plate);
                if (s != -1)
                {
                    lane = i;
                    break;
                }
            }
            if (i == 5)
                printf("\nno such car!!\n");
            else
            {
                printf("\ncar found at lane %d slot %d\n", lane, s);
                del_dq (&front[lane], &rear[lane], s);
            }
        }
        else if (ad == 'Q')
            exit(1);
    }
}
```

```c
/* adds a new element at the end of queue */
void add_dq ( struct node **f, struct node **r, int tb, char *p )
{
    struct node *q ;
    /* create new node */
    q = malloc ( sizeof ( struct node ) ) ;
    strcpy ( q -> plate, p ) ;
    q -> link = NULL ;
    /* if the queue is empty */
    if ( *f == NULL )
        *f = q ;
    else
    {
        if ( tb == BOT )
            ( *r ) -> link = q ;
        else
        {
            q -> link = *f ;
            *f = q ;
            return ;
        }
    }
    *r = q ;
}
```

```c
char* del_dq ( struct node **f, struct node **r, int n )
{
    struct node *q, *top = NULL ;
    /* if queue is empty */
    if ( *f == NULL )
        printf ( "queue is empty" ) ;
    else
    {
        if ( n == 0 )
        {
            strcpy ( temp, ( *f ) -> plate ) ;
            q = *f ;
            *f = ( *f ) -> link ;
            free ( q ) ;
            return temp ;
        }
        /* locate node */
        for ( i = 0 ; i < n ; i++ )
        {
            /* drive out cars */
            push ( &top, ( *f ) -> plate ) ;
            /* delete the node */
            q = *f ;
            *f = q -> link ;
            free ( q ) ;
        }
        /* delete the nth node */
        q = *f ;
        *f = q -> link ;
        free ( q ) ;
        for ( i = 0 ; i < n ; i++ )
        {
            strcpy ( temp, pop ( &top ) ) ;
            /* add the node */
            add_dq ( f, r, TOP, temp ) ;
        }
    }
    return temp ;
}
```

```c
count ( struct node *q )
{
    int c = 0 ;
    /* traverse the entire linked list */
    while ( q!= NULL )
    {
        q = q -> link ;
        c++ ;
    }
    return c ;
}
```

```c
search ( struct node *q, char *p )
{
    int s = -1, c = 0 ;
    while ( q != NULL )
    {
        if ( strcmp ( p, q -> plate ) == 0 )
        {
            s = c ;
            break ;
        }
        else
        {
            q = q -> link ;
            c++ ;
        }
    }
    return ( s ) ;
}
```

```c
/* adds a new element to the top of stack */
void push ( struct node **s, char* item )
{
    struct node *q ;
    q = ( struct node* ) malloc ( sizeof ( struct node ) ) ;
    strcpy ( q -> plate, item ) ;
    q -> link = *s ;
    *s = q ;
}
```

```c
/* removes an element from top of stack */
char* pop ( struct node **s )
{
    struct node *q ;
    /* if stack is empty */
    if ( *s == NULL )
    {
        return NULL ;
    }
    else
    {
        q = *s ;
        strcpy ( temp, q -> plate ) ;
        *s = q -> link ;
        free ( q ) ;
        return ( temp ) ;
    }
}
```

```c
q_display ( struct node *q )
{
    while( q != NULL )
    {
        printf ( "%s", q -> plate ) ;
        q = q -> link ;
    }
    printf ( "\n" ) ;
}
```
