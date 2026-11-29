If the top of the stack has reached the end of allocated memory then there isn't any room for a new element. Otherwise, this code executes:

```
    memcpy(top, data, sizeof(DATA));
    top = top + 1;
    ok = 1;
```

This uses memcpy() to copy the data, a new item, which here happens to be a struct, at the location of the top of the stack. It then increments the top pointer. This is another example of pointer arithmetic. My code increments top by the size of one element of the type to which top points — here that's a DATA struct.

When you take something off a stack you are usually said to pop it off. And that's what my pop() function does:

```
    DATA *pop() {
        DATA *data;

        if (top == base) {        // empty stack
            data = NULL;
        } else {
            top = top - 1;        // get the top item
            data = top;           // and return it
        }
        return data;
    }
```

The pop() function is the exact reverse of the push() function. It tests if top equals base — in which case there is nothing left to pop. It's an empty stack. Otherwise it decrements the top pointer and returns a pointer to the data struct to be removed.

In main() a do...while loop calls pop() for each data item in the stack. Its pdata variable is a pointer to a DATA item so that lets me get at the data fields: a and b:

```
    do {
        pdata = pop();
        if (pdata != NULL) printf("data popped is %d : %f\n", pdata->a, pdata->b);
    } while (pdata != NULL);
```

Be careful, however. When you pop an item off the stack that item's data is not deleted from memory. All that happens is that the pointer referencing the top item is moved up and down. It is this pointer that tells you where the last valid element in the stack occurs.

It would be quite possible to read data from memory areas anywhere in the stack structure — between the base and end pointers. But if you read data in a location above the top pointer that would be an error.