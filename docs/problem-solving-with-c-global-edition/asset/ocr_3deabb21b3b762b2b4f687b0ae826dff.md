# DISPLAY 13.6 Searching a Linked List

![](bbox=[0.136, 0.125, 0.775, 0.795])

We still must go back and take care of the empty list. If we check our code, we find that there is a problem with the empty list. If the list is empty, then here is equal to NULL and hence the following expressions are undefined:

```
here->data
here->link
```