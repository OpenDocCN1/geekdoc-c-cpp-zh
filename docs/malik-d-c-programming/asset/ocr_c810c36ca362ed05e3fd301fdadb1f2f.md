Now that we know how to declare a vector sequence container, let us discuss how to manipulate the data stored in a vector container. In order to manipulate the data in a vector container, we must know the following basic operations:

+   - Item insertion
+   - Item deletion
+   - Stepping through the elements of a vector container

The elements in a vector container can be accessed directly by using the operations given in Table 21-2. The name of the function is shown in bold.

# TABLE 21-2 Operations to Access the Elements of a Vector Container

| Expression | Description |
| :--- | :--- |
| `vecList.at(index)` | Returns the element at the position specified by `index`. |
| `vecList[index]` | Returns the element at the position specified by `index`. |
| `vecList.front()` | Returns the first element. (Does not check whether the container is empty.) |
| `vecList.back()` | Returns the last element. (Does not check whether the container is empty.) |

From Table 21-2, it follows that the elements in a vector can be processed just as they can in an array. See Example 21-1. (Recall that in C++, arrays start at location 0. Similarly, the first element in a vector container is at location 0.)

# EXAMPLE 21-1

Consider the following statement, which declares `intList` to be a vector container of size 5 with an element type of `int`:

```
vector<int> intList(5);
```

You can use a loop, such as the following, to store elements into `intList`:

```
for (int j = 0; j < 5; j++)
   intList[j] = j;
```

Similarly, you can use a `for` loop to output the elements of `intList`.