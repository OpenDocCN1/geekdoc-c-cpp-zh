```
cout << endl;
cout << endl << "In descending sequence the values you entered are:" << endl;
sort(data.rbegin(), data.rend());
for(iter = data.begin(); iter != data.end(); iter++)
    cout << *iter << " ";
cout << endl;
// Calculate the sum of the elements
cout << endl << "The sum of the elements in the queue is: "
    << accumulate(data.begin(), data.end(), 0) << endl;
return 0;
}
```

Here is some sample output from this program:

```
Enter a series of non-zero integers separated by spaces. Enter 0 to end.
405 302 1 23 67 34 56 111 56 99 77 82 3 23 34 111 89 0
The values you entered are:
89 111 34 23 3 82 77 99 56 111 56 34 67 23 1 302 405
In reverse order the values you entered are:
405 302 1 23 67 34 56 111 56 99 77 82 3 23 34 111 89
In descending sequence the values you entered are:
405 302 111 111 99 89 82 77 67 56 56 34 34 23 23 3 1
The sum of the elements in the queue is: 1573
```

# How It Works

You create the double-ended queue container and two iterator variables at the beginning of main():

```
deque<int> data;
deque<int>::iterator iter; // Stores an iterator
deque<int>::reverse_iterator riter; // Stores a reverse iterator
```

The data container is empty to start with. You will be using the iter variable for storing an iterator that accesses the queue elements in a forward direction, and the riter variable for storing a reverse iterator. iter and riter are of different types, but they are both random access iterators in the case of a deque<> container. This means you can increment or decrement them, or add or subtract integer values. The iterator types are defined within the container class, so you always get the type of iterator that is suited to the organization of the container. For vector and double-ended queue containers, you get random access iterators.

The input is read in a while loop:

```
int value(0);
while(cin >> value, value != 0)
    data.push_front(value);
```