breaking a list down by separating it into its head and tail, and then recursively solving the problem on the tail. The base case will usually be when the list on which the operation is to be performed is empty, or in some cases, has only one item.

# Recursive List Functions

Let's write some recursive linked list functions. The function

```
int size(ListNode *ptr)
```

takes as parameter a pointer to the head node of a linked list and returns the number of elements stored in the list. If the list is empty, its size is zero:

```
if (ptr == nullPtr) return 0;
```

But if a list is nonempty, its size will be one more than the size of its tail:

```
if (ptr != nullPtr) return 1 + size(ptr->next);
```

Putting these two observations together, we arrive at the following code for the size() function:

```
int size(ListNode *ptr)
{
    if (ptr == nullPtr)
        return 0;
    else
        return 1 + size(ptr->next);
}
```

Consider now a recursive strategy for a function

```
void displayList(ListNode *ptr)
```

that takes a pointer to the head node of a list and prints the list elements. There is nothing to print if the list is empty. To display a nonempty list, we first display the element stored in the head node

```
cout << ptr->value << " ";
```

and then recursively display the tail of the list. Because the tail of the list is given by ptr->next, we arrive at the following code:

```
void displayList(ListNode *ptr)
{
    if (ptr != nullPtr)
    {
        cout << ptr->value << " ";
        displayList(ptr->next);
    }
}
```

Program 17-7 gathers these two functions together and illustrates their use. The program reads data from a file Numberfile.dat that can be found on the book's companion website.