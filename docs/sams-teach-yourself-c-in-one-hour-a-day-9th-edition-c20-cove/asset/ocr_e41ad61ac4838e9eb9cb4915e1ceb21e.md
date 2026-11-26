```
41: cout << "The contents of the deque after erasing an element ";
42: cout << "from the top and bottom are:" << endl;
43:
44: // Display contents again: this time using iterators
45: // if on older compilers, remove auto and uncomment next line
46: // deque<int>::iterator element;
47: for(auto element = intDeque.begin();
48: element != intDeque.end();
49: ++ element)
50: {
51: size_t Offset = distance(intDeque.begin(), element);
52: cout << "Element [" << Offset << "] = " << *element << endl;
53: }
54:
55: intDeque.clear();
56: if(intDeque.empty())
57: cout << "The container is now empty" << endl;
58:
59: return 0;
60: }
```

# Output

The contents of the deque after inserting elements at the top and bottom is
Element [0] = 0
Element [1] = 1
Element [2] = 2
Element [3] = 3
Element [4] = 4
Element [5] = 5

The contents of the deque after erasing an element from the top and bottom
Element [0] = 1
Element [1] = 2
Element [2] = 3
Element [3] = 4

The container is now empty

# Analysis

Line 9 instantiates a deque of integers. Note how similar this syntax is to the instantiation of a vector of integers. Lines 12 through 14 display the use of the deque member function push_back() followed by push_front() in Lines 17 through 19. The latter distinguishes the deque from vector. As shown in Line 36, pop_front() deletes the first element in the deque. The mechanism that displays the contents of deque in Lines 25 through 31 uses array-