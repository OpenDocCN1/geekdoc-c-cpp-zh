# Stack using linked list

# **Example 8.5:**

```
1. #include<stdio.h>
2. #include<stdio.h>
3.
4. struct stackNode_t{
5.     int value;
6.     stackNode_t *next;
7. };
8. typedef stackNode_t* stackPtr;
9. #define ERROR_VALUE -99999
```

```
1. void StackPush(stackPtr* dPtrHead, int value)
2. {
3.     stackPtr tempNode=(stackPtr)malloc(sizeof(stackNode_t));
4.     if(!tempNode)
5.     {
6.         Printf("memory shortage unable to push");
7.         return;
8.     }
9.     tempNode->value=value;
10.    tempNode->next=*dPtrHead;
11.    *dPtrHead=tempNode;
12. }
```

**Analysis:** Stack implemented using a linked list is simply insertion and deletion at the head of the linked list.
In StackPush() function, memory is created for one node. Then the value is stored into that node. Finally, the node is inserted at the beginning of the list.

# **PopNode**

Implement popNode function that will return a first node pointer of the stack

# **Example 8.6:**