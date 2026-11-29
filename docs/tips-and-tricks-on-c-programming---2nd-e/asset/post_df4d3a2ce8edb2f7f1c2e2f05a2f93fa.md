

```
if (cur->next == NULL)
{
    printf("\n This function can't delete the last node\n ");
    return;
}
front = cur->next;
cur->data = front->data;
cur->next = front->next;
free(front);
}
```

### Explanation

This function delete_node takes parameter as the address of the node which is to be deleted. Now in order to delete that node we require the address of its previous node. So that we can store this address into the address part of the node next to the one being deleted and then free the node to delete. But here we only have the address of the node to be deleted. So what we have done here is, simply copied the content of the next node and stored it in the current node (of which we have the address and is supposed to be deleted) and then deleted the next node as usual.

## P. 43. How to write a function that can reverse a linked list?

### Solution

```
reverse(struct node *base)
{
    struct node *back, *cur, *front;
    front = base;
    cur = NULL;

    while(front)
    {
        back = cur;
        cur = front;
        front = front->next;
        cur->next = back;
    }
}
```

### Explanation

In the solution we have taken 3 pointers - back, cur and front. The main objective of the above function is to store the address of the previous node in the address part of current node so that the list will get reversed. At first we assign the base address of the list passed to this function, into front and cur to NULL. Then we start a loop that runs till the last node has not been processed.

The first line back = cur assigns NULL to back. The second line cur = front will assign the base address to cur and the line front = front->next makes front point to the next node. Now cur->next = back will store NULL in the address part of the first node which indicates that this is the last node. Thus the first node has now become the last node. This process will continue and each time the node pointed by cur will progress by storing the address of the previous node pointed by back. Every time the next node address comes from front->next till front points to the last node whose next part contains null, thereby assigning null to front, which results in the loop termination.

## P. 44. How to check whether a given linked list is circular or not? (Use only one pointer to increase efficiencies)

### Solution

```
iscircular(struct node *base)
{
    while(base->next && base != base->next)
        base->next = base->next->next;
    return(base->next == base);
}
```

### Explanation

We have taken a loop which will continue till the last node. Here we skip the nodes to the next of the base and assign the next to next node of base to base next pointer.

And continue till the condition and after the loop we check if the base next pointer will point to base then there is a cycle otherwise no cycle.

## P. 45. Write a recursive function to find the maximum number from an arbitrary array.

### Solution

```
#include "time.h"
#include "stdio.h"
main()
{
    int magnitude,*array,loop,max;
    printf("Enter The magnitude of the array : ");
    scanf("%d",&magnitude);
    array=(int *)malloc(magnitude);
    srand((unsigned)time(NULL));
    printf("The generated array is :");
    for(loop = 0;loop<magnitude;loop++)
    {
        *(array+loop) = rand()%256;
        printf("%d\t",*(array+loop));
    }
    max=find_max(array,magnitude);
    printf("\n The Maximum Element from the array is :%d\n",max);
}

int find_max(int *array,int n)
{
    static int max;
    if(n==0)
        return;
    if(*array>max)
        max = *array;
    find_max(array+1,--n);
    return max;
}
```

### Explanation

To calculate the maximum number from an arbitrary array we can use a recursive function find_max as defined above. This function takes two arguments, one is the array name and the second one is the number of elements present in the array. Now we call this function recursively for n times and for every time, we check the value present at each index with max. In a situation where the number is greater than the value of max we will assign it to max. At the end we return it to the calling function. The variable max has been declared as static for retaining the value till the end of the program.

## P. 46. Write a program to find the largest palindrome of a given string.

### Solution

```
is_palindrome(char *str, int len)
{
    int l=0;
    for(len--; str[l]==str[len];len--,l++);
    if (l < len ) return 0;
    return 1;
}

int find_largest_palindrome(char *source, char *big_buf)
{
    int len = strlen(source);
    int ii;
    int pal_len;
    int j;
    int num_substr;
    for(pal_len = len; pal_len > 0; pal_len--)
    {
        num_substr = len - pal_len + 1;
        for (j=0; j<num_substr; j++)
        {
            if (is_palindrome(source + j, pal_len))
            {
                memcpy(big_buf, source+j, pal_len);
                big_buf[pal_len] = 0;
                return pal_len;
            }
        }
    }
    return 0;
}

void main()
{
    char st[20], st1[20];
    int x;
    printf("\nEnter the string : ");
    gets(st);
    x=find_largest_palindrome(st,st1);
    printf("\nThe length is %d and string %s",x,st1);
}
```

### Explanation

Here we are finding the largest string which is a palindrome. We are using two functions, one is is_palindrome and find_largest_palindrome. The function is_palindrome takes two arguments, one is the string and the other is the buffer to store the string, which checks whether the string passed to it is a palindrome or not. Then the function find_largest_palindrome is used to find the largest palindrome. Here in this function we use two loops. The outer loop's counter starts from the length of the string passed to it and the loop continues till counter becomes zero. And in each iteration of the outer loop the inner loop finds all possible strings of length pal_len and each string is checked for the palindrome. If a string is found to be palindrome then function returns the length of the string. And the buffer st1 contains the largest palindrome string.

## P. 47. Write a method to find out the kth largest element in an array having n number of distinct elements.

### Solution

```
#include "time.h"
#include "stdio.h"
main()
{
    int magnitude,*array,loop,nthlarge, element;
    printf("Enter The magnitude of the array :");
    scanf("%d",&magnitude);
    array=(int *)malloc(magnitude);
    srand((unsigned)time(NULL));
    printf("The generated array is :");
    for(loop = 0;loop<magnitude;loop++)
    {
        *(array+loop) = rand()%256;
        printf("%d\t",*(array+loop));
    }
    printf("Enter Which Largest element you want to search :");
    scanf("%d",&nthlarge);
    element = find_nthlargest(array, magnitude, nthlarge);
    printf("The %d largest Element is %d", nthlarge, element);
}

int find_nthlargest(int *array,int len, int large)
{
    int outer, inner, temp;
    for(outer = 0; outer < len; outer++)
    {
        for(inner = 0; inner < len - outer - 1; inner++)
        {
            if(*(array + inner) > *(array + (inner + 1)))
            {
                temp = *(array + inner);
                *(array + inner) = *(array + (inner + 1));
                *(array + (inner + 1)) = temp;
            }
            if(outer == large)
                break;
        }
    }
    return *(array + (len - large));
}
```

### Explanation

The above function takes 3 parameters.

- 1. The array having distinct elements
- 2. No of elements present in the array (n)
- 3. Which largest number do you want to find (k).

So here we implement the logic of bubble sort. The bubble sort algorithm says that after first iteration the largest element is in its appropriate position. So we are just required to perform kth iteration. So that after kth iteration the kth largest number is at its original position. So when the value of j is equal to k we come out from the loop, and return a[n-k] which is nothing but the kth largest number.

## P. 48. What is the efficient way to find the middle element of a linked list?

### Solution

```
find_middle(struct node *base)
{
    struct node *ptr, *dptr;
    ptr = dptr = base;
    while(dptr && dptr->next)
    {
        if(dptr->next->next)
            ptr = ptr->next;
        dptr = dptr->next->next;
    }
    return(dptr->data);
}
```

### Explanation

Single linked list is a list which consists of some nodes and there is a link between the nodes. It is a one-way communication hence we can go on visiting node by node through the entire list starting from the base node to the last. The position of the middle node is nothing but the total number of nodes divided by two. In order to get the middle node without traversing the entire list is done by using two pointers at the list.

Set two pointers to the base address of linked list. Move one pointer node by node and move the other pointer two nodes at

