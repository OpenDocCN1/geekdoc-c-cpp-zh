```
cout << "String using forward
iterators: ";
for (it=str.begin(); it!=str.end();
it++)
cout << *it;
cout << endl;

// Displaying reverse string
cout << "Reverse string using
reverse iterators: ";
for (it1=str.rbegin(); it1!=str.
rend(); it1++)
cout << *it1;
cout << endl;

return 0;
}
```

# Output:

String using forward iterators:
helloeveryone
Reverse string using reverse iterators:
enoyreveolleh

# Functions Manipulation

+   copy("char array", len, pos): This method copies the substring from the destination character array specified in the parameters. It has three arguments: a target char array, a length to copy, and a starting point in the string to copy from.

+   swap(): switches one string with another.