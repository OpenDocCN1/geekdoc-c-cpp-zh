```
13: }
14:
15: ~MyBuffer()
16: {
17: cout << "Destructor releasing allocated memory" << endl;
18: delete[] myNums; // free allocated memory
19: }
20:
21: // other set and get functions to work with myNums
22: };
23:
24: int main()
25: {
26: cout << "How many integers would you like to store?" << endl;
27: unsigned int numsToStore = 0;
28: cin >> numsToStore;
29:
30: MyBuffer buf(numsToStore);
31:
32: return 0;
33: }
34: }
```

# Output

How many integers would you like to store? 200
Constructor allocates 200 integers
Destructor releasing allocated memory

Another run:

How many integers would you like to store? 200000
Constructor allocates 200000 integers
Destructor releasing allocated memory

# Analysis

The class MyBuffer essentially encapsulates the pointer MyBuffer::myNums and relieves you of the task of allocating memory as well as deallocating it in good time. The lines of utmost interest in this case are the constructor (...) in Lines 9 through 13 and the destructor ~MyBuffer() in Lines 15 through 19. The overloaded constructor enforces object creation with a compulsory input parameter length that contains the number of elements to be dynamically allocated. The destructor code does the job of ensuring that the memory allocated in the constructor is automatically returned to the system. It complements new in the constructor and performs delete[]. Note that nowhere in main() is there a new or a delete. In addition to abstracting the implementation of memory management from the user, the class MyBuffer also ensures technical correctness in releasing allocated memory. The destructor