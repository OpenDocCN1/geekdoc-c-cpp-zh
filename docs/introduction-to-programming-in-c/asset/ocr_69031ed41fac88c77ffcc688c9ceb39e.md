```
// use iterator bounds – begin and end – to display vector
for (pf = v.begin(); pf != v.end(); pf++)
    cout << *pf << ' ';
v.push_back(4);
v.push_back(5);
cout << endl
<< "After adding two more elements the size of vector now is : "
<< v.size() << endl
<< "The capacity of vector now is: " << v.capacity() << endl
<< "Contents of vector displayed using iterator: ";
for (pf = v.begin(); pf != v.end(); pf++)
    cout << *pf << ' ';
cout << endl
<< "Contents of vector displayed using reverse iterator: ";
std::vector<int>::reverse_iterator pr; // declare reverse iterator
// object
// use reverse iterator bounds – begin and end – to display vector
for (pr = v.rbegin(); pr != v.rend(); ++pr)
    cout << *pr << ' ';
cout << endl;
return 0;
}
```

The output from this program is shown below. We see that the initial size and capacity of the vector are both zero. However, we see that the capacity of the vector is reported as generally being higher than that of the size. We note that the number of the capacity after the initial size is a power of 2. Thus, when the size of a vector becomes equal to the capacity, this data structure automatically allocates double the current amount of Heap memory.

```
The initial size of vector is: 0
The initial capacity of vector is: 0
After adding three elements the size of vector now is : 3
The capacity of vector now is: 4
Contents of vector displayed using iterator: 1 2 3
After adding two more elements the size of vector now is : 5
The capacity of vector now is: 8
Contents of vector displayed using iterator: 1 2 3 4 5
Contents of vector displayed using reverse iterator: 5 4 3 2 1
```