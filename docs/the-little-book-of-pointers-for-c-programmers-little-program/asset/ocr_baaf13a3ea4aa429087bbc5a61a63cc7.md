If I enter 0, the first element is deleted. If I enter 4, the last element is deleted. If I enter an incorrect index, one that doesn’t exist (here 10), nothing is removed but I see an error message.

```
the length of the queue is 5
enter the index of the queue entry ... 10
ERROR: cannot remove at 10
the length of the queue is 5
data is 0
data is 1
data is 2
data is 3
data is 4
```

Incidentally, if you want to remove *all* elements above a certain index, you can just put this code inside a loop:

```
do {
	temp = remove_at(&list, requested_index);
	if (temp != NULL) {
		printf("OK: data removed at %d is %d\n", requested_index, temp->data);
		free(temp);
	} else {
		printf("ERROR: cannot remove at %d\n", requested_index);
	}
} while (temp != NULL);
```

This time, I enter the index 3, the element at that index and at all higher indexes will be removed. First the matching item (index 3) is removed, the next item in the list becomes the new element at index 3. The loop executes again and so this element is also removed and so on to the end of the list – in this case until the ‘error condition’ occurs because there is no longer an element at index 3.

```
the length of the queue is 5
enter the index of the queue entry ... 3
OK: data removed at 3 is 3
OK: data removed at 3 is 4
ERROR: cannot remove at 3
the length of the queue is 3
data is 0
data is 1
data is 2
```