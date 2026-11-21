# DISPLAY 18.17 The Generic find Function (part 2 of 2)

```
vector<char>::const_iterator where;
where = find(line.begin(), line.end(), 'e');
// where is located at the first occurrence of 'e' in line.

vector<char>::const_iterator p;
cout << "You entered the following before you entered your first e:\n";
for (p = line.begin(); p != where; p++)
    cout << *p;
cout << endl;
cout << "You entered the following after that:\n";
for (p = where; p != line.end(); p++)
    cout << *p;
cout << endl;

cout << "End of demonstration.\n";
return 0;
}
```

> if find does not find what it is looking for, it returns its second argument.

# Sample Dialogue 1

Enter a line of text
A line of text.
You entered the following before you entered your first e:
A lin
You entered the following after that:
e of text.
End of demonstration.

# Sample Dialogue 2

Enter a line of text
I will not!
You entered the following before you entered your first e:
I will not!
You entered the following after that:
End of demonstration.

> what find does not find it is looking for; it returns line.end().

Does find work with absolutely any container classes? No, not quite. To start with, it takes iterators as arguments, and some containers, such as stack, do not have iterators. To use the find function, the container must have iterators, the elements must be stored in a linear sequence so that the