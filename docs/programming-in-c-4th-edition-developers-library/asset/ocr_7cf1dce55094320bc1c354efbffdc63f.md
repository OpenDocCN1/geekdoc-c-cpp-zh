identify the end of the list. This is needed so that a procedure that searches through the list, for example, can tell when it has reached the final element in the list. By convention, a constant value of 0 is used for such a purpose and is known as the *null pointer*. You can use the null pointer to mark the end of a list by storing this value in the pointer field of the last entry of the list.¹

1. A null pointer is not necessarily internally represented as the value 0. However, the compiler must recognize assignment of the constant 0 to a pointer as assigning the null pointer. This also applies to comparing a pointer against the constant 0: The compiler interprets this as a test to see if the pointer is null.

In your three-entry list, you can mark its end by storing the null pointer in n3.next:

```
n3.next = (struct entry *) 0;
```

You see in Chapter 12, “The Preprocessor,” how this assignment statement can be made a bit more readable.

The type cast operator is used to cast the constant 0 to the appropriate type (“pointer to struct entry”). It’s not required, but makes the statement more readable.

Figure 10.8 depicts the linked list from Program 10.6, with a struct entry pointer called list_pointer pointing to the start of the list and the n3.next field set to the null pointer.

![](bbox=[0.112, 0.51, 0.925, 0.88])

Figure 10.8 Linked list showing list pointer and terminating null.

Program 10.7 incorporates the concepts just described. The program uses a