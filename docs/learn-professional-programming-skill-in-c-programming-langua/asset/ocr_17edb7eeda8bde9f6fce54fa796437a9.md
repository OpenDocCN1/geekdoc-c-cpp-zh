```
for(it = lst.begin(); it != lst.end(); it++)
sum = sum + (*it); //add elements of the list
cout<<"Sum of the list = "<<sum;
getch();
return 0;
}
```

This program would display the following output:
Sum of the list = 15

# Stack Container

A stack is a sequence container that stores the elements in a linear sequential order. A stack has only one end that is used for both the insertion and deletion of elements. The insertion of new elements in a stack container is called push operation and the deletion of elements from a stack container is called pop operation. When we insert an element in a stack container then the new inserted element is stored after the current or the last inserted element of the stack. A stack container does not allow us to insert an element at a specified location or delete an element from a specified location. A stack container works on the principles of LIFO (Last in Fist Out) or FIFO (First in Last Out). It means that the last inserted element will be removed first, the second last inserted element will be removed second, and in this way the first inserted element will be removed last. The position of the current element of a stack is called top position. When we insert an element in a stack then we increment the top position by one and when we delete an element from the stack then we decrement the top position by one. The header file for the stack container class is <stack>. The stack container is represented by a built-in keyword stack.

# Declaration of Stack Container

A stack container is declared from the constructor of the stack container class. We can declare any type of stack container by specifying the data type of the stack container within < and > operators. Following is the general declaration of the stack container.

```
stack <data_type> stack_name;
```