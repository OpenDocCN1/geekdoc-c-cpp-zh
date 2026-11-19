```
deleteAll(ptrToHead);break;
case 'p':
print_all(*ptrToHead);break;
case 'q':
deleteAll(ptrToHead); // free all memory when quit
break;
default:
printf("Invalid input\\n");
}
};
```

The relationship between the container struct and the person struct is illustrated in Figure 2.30. Notice that the head pointer is declared as a local variable in the main function, which is not visible in the other functions, and thus, we need to use parameter passing to access and to modify the head pointer. To read the head pointer, we can use call-by-value parameter passing, which are used in the functions search and printAll. In the functions deleteOne and deleteAll, we need to modify the head pointer, and we need to pass the address of head pointer into these functions, which is thus a pointer to a pointer.

![](bbox=[0.193, 0.385, 0.792, 0.635])

Figure 2.30. A linked list of containers, with pointers to a person node and to the next container.

In the following, we provide the remaining functions listed in the forward declaration part and discuss their implementation.

```
/******************************************************************/
// Delete the first person node in the linked list.
void deleteOne(struct container** ptrToHead) {
int i = 0;
struct container *toDelete = NULL;
if (*ptrToHead == NULL) {
printf("\\nThe list is empty. Nothing was deleted.\\n");
}
else if ((*ptrToHead)->next == NULL) {
free((*ptrToHead)->plink);
```