```
while (true) {
    cout << "Enter a number to add (0 to stop): ";
    cin >> num;
    if (num == 0) {
        break;
    }
    myVector.push_back(num);
}
while (true) {
    cout << "Enter a number to lookup (0 to stop): ";
    cin >> num;
    if (num == 0) {
        break;
    }
    auto end = myVector.end();
    auto it = find(myVector.begin(), end, num);
    if (it == end) {
        cout << "Could not find " << num << endl;
    } else {
        cout << "Found " << *it << endl;
    }
}
return 0;
```

Code snippet from AlgorithmOverview/Find.cpp

The call to find() is made with myVector.begin() and end as arguments, where end is defined as myVector.end() for this example, myVector. In order to search all the elements of the vector. If you want to search in a sub range, you can change the first argument to the find() method and the value of the end iterator.

Here is a sample run of the program:

```
Enter a number to add (0 to stop): 3
Enter a number to add (0 to stop): 4
Enter a number to add (0 to stop): 5
Enter a number to add (0 to stop): 6
Enter a number to add (0 to stop): 0
Enter a number to lookup (0 to stop): 5
Found 5
Enter a number to lookup (0 to stop): 8
Could not find 8
Enter a number to lookup (0 to stop): 4
Found 4
Enter a number to lookup (0 to stop): 2
Could not find 2
Enter a number to lookup (0 to stop): 0
```

Some containers, such as map and set, provide their own versions of find() as class methods.