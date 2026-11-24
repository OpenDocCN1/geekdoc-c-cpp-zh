structure, and not the structure itself. This distinction is important and can quickly lead to programming errors if it is not fully understood.

The structure member operator . and the structure pointer operator -> have the same precedence in the C language. In expressions such as the preceding one, where both operators are used, the operators are evaluated from left to right. Therefore, the expression is evaluated as

```
i = (n1.next)->value;
```

which is what was intended.

The second printf() call in Program 10.6 displays the value member that is pointed to by n2.next. Because you set n2.next to point to n3, the contents of n3.value are displayed by the program.

As mentioned, the concept of a linked list is a very powerful one in programming. Linked lists greatly simplify operations such as the insertion and removal of elements from large lists of sorted items.

For example, if n1, n2, and n3 are as defined previously, you can easily remove n2 from the list simply by setting the next field of n1 to point to whatever n2 is pointing to:

```
n1.next = n2.next;
```

This statement has the effect of copying the pointer contained in n2.next into n1.next, and, because n2.next was set to point to n3, n1.next is now pointing to n3. Furthermore, because n1 no longer points to n2, you have effectively removed it from your list. Figure 10.6 depicts this situation after the preceding statement is executed. Of course, you could have set n1 pointing to n3 directly with the statement

```
n1.next = &n3;
```