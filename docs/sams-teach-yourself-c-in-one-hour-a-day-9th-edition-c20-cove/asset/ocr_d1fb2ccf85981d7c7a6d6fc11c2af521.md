```
8: public:
9:     MyBuffer(unsigned int length)
10:     {
11:         cout << "Constructor allocates " << length << " integers" << endl
12:         myNums = new int[length]; // allocate memory
13:     }
14:
15:     ~MyBuffer()
16:     {
17:         cout << "Destructor releasing allocated memory" << endl;
18:         delete[] myNums; // free allocated memory
19:     }
20:
21:     // other set and get functions to work with myNums
22: };
23:
24: void UseMyBuf(MyBuffer copyBuf)
25: {
26:     cout << "Copy of buf will be destructed when function ends" << endl
27: }
28:
29: int main()
30: {
31:     cout << "How many integers would you like to store? ";
32:     unsigned int numsToStore = 0;
33:     cin >> numsToStore;
34:
35:     MyBuffer buf(numsToStore);
36:     UseMyBuf(buf); // send a copy
37:
38:     return 0; // crash, at destruction of buf
39: }
```

# Output

How many integers would you like to store? 25
Constructor allocates 25 integers
Copy of buf will be destructed when function ends
Destructor releasing allocated memory
Destructor releasing allocated memory