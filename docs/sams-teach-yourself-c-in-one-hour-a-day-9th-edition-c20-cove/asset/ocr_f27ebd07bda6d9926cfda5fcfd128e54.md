```
108: {
109:   MyBuffer buf1(5);
110:   MyBuffer buf2(15);
111:
112:   cout << "Concatenation at object instantiation: " << endl;
113:   MyBuffer buf3(buf1 + buf2);
114:   MyBuffer bufSum(1);
115:
116:   cout << "Concatenation at assignment: " << endl;
117:   bufSum = buf1 + buf2 + buf3;
118:
119:   return 0;
120: }
```

# Output

Output without the move constructor and move assignment operator:

```
Constructing new instance with 5 elements
Constructing new instance with 15 elements
Concatenation at object instantiation:
Operator + concatenating
Constructing new instance with 20 elements
Copy constructor creating deep copy
Constructing new instance with 1 elements
Concatenation at assignment:
Operator + concatenating
Constructing new instance with 20 elements
Copy constructor creating deep copy
Operator + concatenating
Constructing new instance with 40 elements
Copy constructor creating deep copy
Copy Assignment creating deep copy
```

Output with the move constructor and move assignment operator enabled (MSVC):

```
Constructing new instance with 5 elements
Constructing new instance with 15 elements
Concatenation at object instantiation:
Operator + concatenating
Constructing new instance with 20 elements
Move constructor transferring ownership
Constructing new instance with 1 elements
Concatenation at assignment:
Operator + concatenating
```