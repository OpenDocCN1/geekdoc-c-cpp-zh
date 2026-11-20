```
cout << "Line 14: newVList: ";
print(newVList);
```

```
//inner_product function
sum = inner_product(veclist.begin(), veclist.end(),
newVList.begin(), 0);
```

```
cout << "Line 17: Inner product of veclist "
<< "and newVList: " << sum << endl;
```

```
sum = inner_product(veclist.begin(), veclist.end(),
newVList.begin(), 0,
plus<int>(), minus<int>());
```

```
cout << "Line 19: Inner product of veclist and "
<< "newVList, using - for *: "
<< sum << endl;
```

```
//partial_sum function
partial_sum(veclist.begin(), veclist.end(),
newVList.begin());
```

```
cout << "Line 21: newVList with partial sum : ";
print(newVList);
```

```
//partial_sum: the default + is replaced by *
partial_sum(veclist.begin(), veclist.end(),
newVList.begin(), multiplies<int>());
```

```
cout << "Line 24: newVList with partial "
<< "multiplication: " << endl
print(newVList);
```

```
return 0;
}
```

```
void print(vector<int> vList)
{
ostream_iterator<int> screenOut(cout, " ");
copy(vList.begin(), vList.end(), screenOut);
cout << endl;
}
```

# Sample Run:

Line 4: veclist: 1 2 3 4 5 6 7 8
Line 7: Sum of the elements of veclist = 36
Line 9: Product of the elements of veclist = 40320
Line 11: newVList: 1 1 1 1 1 1 1 1
Line 14: newVList: 1 2 6 12 20 30 42 56