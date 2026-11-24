first points to last and last points to null. The print statement prints out the various values and
the addresses of the records. Thus a meaningful linked list having two nodes has been created.

# Appending a Node in Linked List

Appending always means adding a record at the end of the list. The program for appending a
record is given below:

```
/*Example E18X5/
/*append a node in linked list*/
#include <stdio.h>
#include <malloc.h>
#include <string.h>

typedef struct
{
 char item[10];
 float price;
 struct list *next;
}list;

int main()
{
 list *first, *last, *app, *mem1;
 first=calloc(1, sizeof(list));
 strcpy(first->item,"tamarind");
 first->price=6.0;
 last=calloc(1, sizeof(list));
 strcpy(last->item,"mango");
 last->price=4.0;
 last->next=0;
 first->next=last;
 app=calloc(1, sizeof(list));
 last->next=app;
 strcpy(app->item,"banana");
 app->price=2.4;
 app->next=0;
 mem1=last; /*last is copied to mem1*/
 last=app; /*next last is appended item*/
 printf("first item name : %s\n", first->item);
 printf("first price : %f\n", first->price);
 printf("pointer to next record: %d\n", first->next);
 printf("mem1 item name : %s\n", mem1->item);
 printf("mem1 price : %f\n", mem1->price);
 printf("pointer to next record: %d\n", mem1->next);
 printf("appended item name : %s\n", last->item);
 printf("price : %f\n",last->price);
 printf("pointer to next record: %d\n", last->next);
 printf("address of second record: %d\n", mem1);
 printf("address of last record: %d\n", last);
}
```