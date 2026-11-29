```
// process and print minimum and maximum
cout << "minimum: "
     << *min_element(coll.begin(), coll.end())
     << endl;
cout << "maximum: "
     << *max_element(coll.begin(), coll.end())
     << endl;

// print min and max and their distance using minmax_element()
auto mm = minmax_element(coll.begin(), coll.end());
cout << "min: " << * (mm.first) << endl;   // print minimum
cout << "max: " << * (mm.second) << endl;  // print maximum
cout << "distance: " << distance(mm.first, mm.second) << endl;

// process and print minimum and maximum of absolute values
cout << "minimum of absolute values: "
     << *min_element(coll.begin(), coll.end(),
                     absLess)
     << endl;
cout << "maximum of absolute values: "
     << *max_element(coll.begin(), coll.end(),
                     absLess)
     << endl;
}
```

The program has the following output:

```
2 3 4 5 6 -3 -2 -1 0 1 2 3 4 5 6
minimum: -3
maximum: 6
min: -3
max: 6
distance: 9
minimum of absolute values: 0
maximum of absolute values: 6
```

Note that the algorithms return the position of the maximum or minimum element, respectively. Thus, you must use the unary operator * to print their values:

```
auto mm = minmax_element(coll.begin(), coll.end());
cout << "min: " << * (mm.first) << endl;
cout << "max: " << * (mm.second) << endl;
```

Note also that minmax_element() yields the last maximum, so the distance (see Section 9.3.3, page 445) is 9. By using max_element(), the distance would be -1.