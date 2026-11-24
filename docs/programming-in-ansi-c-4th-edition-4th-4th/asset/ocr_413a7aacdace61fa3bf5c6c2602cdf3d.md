![](bbox=[0.05, 0.05, 0.45, 0.22])

![](bbox=[0.05, 0.22, 0.45, 0.42])

![](bbox=[0.05, 0.26, 0.45, 0.42])

# 2. Building a Sorted List

The program in Fig. 13.11 can be used to create a sorted list. This is possible by creating 'one item' list using the create function and then inserting the remaining items one after another using insert function.

A new program that would build a sorted list from a given list of numbers is shown in Fig. 13.12. The main function creates a 'base node' using the first number in the list and then calls the function insert_sort repeatedly to build the entire sorted list. It uses the same sorting algorithm discussed above but does not use any dummy node. Note that the last item points to NULL.

```
Program
#include <stdio.h>
#include <stdlib.h>
#define NULL 0
struct linked_list
{
    int number;
    struct linked_list *next;
};
typedef struct linked_list node;
main()
{
    int n;
```

```
node *head = NULL;
void print(node *p);
node *insert_sort(node *p, int n);
printf("Input the list of numbers.\n");
printf("At the end, type -999.\n");
scanf("%d", &n);
while (n != -999)
{
    if(head == NULL) /* create 'base' node */
    {
        head = (node *)malloc(sizeof(node));
        head->number = n;
        head->next = NULL;
    }
    else /* insert next item */
    {
        head = insert_sort(head,n);
    }
    scanf("%d", &n);
}
printf("\n");
print(head);
printf("\n");
}
```

```
node *insert_sort(node *list, int x)
{
    node *p1, *p2, *p;
    p1 = NULL;
    p2 = list; /* p2 points to first node */
    for( ; p2->number < x ; p2 = p2->next)
    {
        p1 = p2;
        if(p2->next == NULL)
        {
            p2 = p2->next; /* p2 set to NULL */
            break; /* insert new node at end */
        }
    }
```