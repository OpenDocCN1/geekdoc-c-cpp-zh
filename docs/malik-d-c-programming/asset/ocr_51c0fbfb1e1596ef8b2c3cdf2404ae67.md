Because iterator is a typedef defined inside the class vector, we must use the container name (which is vector), the container element type, and the scope resolution operator to use the typedef iterator.

The expression:

```
++intVecIter
```

advances the iterator intVecIter to the next element in the container, and the expression:

```
*intVecIter
```

returns the element at the current iterator position.

Note that these operations are the same as the operations on pointers, discussed in Chapter 12. Recall that when used as a unary operator, * is called the dereferencing operator.

We now discuss how to use an iterator in a vector container to manipulate the data stored in the vector container.

Suppose that we have the following statements:

```
vector<int> intList;          //Line 1
vector<int>::iterator intVecIter;   //Line 2
```

The statement in Line 1 declares intList to be a vector container, and the element type is int. The statement in Line 2 declares intVecIter to be an iterator in a vector container whose element type is int.

# CONTAINERS AND THE FUNCTIONS begin AND end

Every container has the member functions begin and end. The function begin returns the position of the first element in the container; the function end returns the position of one past the last element in the container. Also, these functions have no parameters.

After the following statement executes:

```
intVecIter = intList.begin();
```

the iterator intVecIter points to the first element in the container intList.

The following for loop outputs the elements of intList to the standard output device.

```
for (intVecIter = intList.begin(); intVecIter != intList.end();
     ++intVecIter)
    cout << *intVecIter << " ";
```

Example 21-3 shows how the function insert works with vector objects.