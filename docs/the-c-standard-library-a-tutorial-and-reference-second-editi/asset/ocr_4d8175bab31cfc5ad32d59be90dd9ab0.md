```
// count elements with even value
num = count_if (coll.begin(), coll.end(), // range
                [] (int elem){            // criterion
                    return elem%2==0;
                });
cout << "number of elements with even value: " << num << endl;

// count elements that are greater than value 4
num = count_if (coll.begin(), coll.end(), // range
                [] (int elem){            // criterion
                    return elem>4;
                });
cout << "number of elements greater than 4: " << num << endl;
}
```

The program has the following output:

```
coll:  1 2 3 4 5 6 7 8 9
number of elements equal to 4:        1
number of elements with even value: 4
number of elements greater than 4: 5
```

Instead of using a lambda, which checks whether the element is even, you could use binders like the following expression:

```
std::bind(std::logical_not<bool>(),
          std::bind(std::modulus<int>(), std::placeholders::_1, 2));
```

or even the deprecated expression:

```
std::not1(std::bind2nd(std::modulus<int>(), 2))
```

See Section 10.2.4, page 497, for more details regarding these expressions.

# 11.5.2 Minimum and Maximum

```
ForwardIterator
min_element (ForwardIterator beg, ForwardIterator end)
ForwardIterator
min_element (ForwardIterator beg, ForwardIterator end, CompFunc op)
ForwardIterator
max_element (ForwardIterator beg, ForwardIterator end)
ForwardIterator
max_element (ForwardIterator beg, ForwardIterator end, CompFunc op)
```