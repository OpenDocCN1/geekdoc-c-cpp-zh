![](bbox=[0.21, 0.09, 0.75, 0.23])

Figure 3.6. A pointer variable is created from the stack; a queue object and an int [5] object are created from the heap.

Since any program will be allocated to only a limited amount of memory, garbage collection is extremely important, especially for those programs that continuously add and delete data. In Java, an automatic and expensive garbage-collection mechanism is implemented to collect unused memory. It is expensive because the system has to maintain a reference counter associated with each object created. When the reference counter drops to zero, the object is no longer accessible and thus can be collected. C++ does not have an automatic garbage-collection mechanism. The garbage is partially collected by the system and partially the responsibility of the programmers. Table 3.1 summarizes the memory allocation and deallocation mechanisms, and the applications of static, stack, and heap memory.

| Memory | Allocation | Deallocation | Application |
| :--- | :--- | :--- | :--- |
| Static | Global variables: declared outside any class or function; local variables with static prefix | Deallocated by the system when the main function exits | Unique copy in global or local context |
| Stack | Local variables declared in a function | Deallocated by the system when the function exits | Temporary variable used in a function |
| Heap | Use malloc in C; or use new in C++ | The programmer must explicitly use free in C; or use delete in C++ | Variables that should never go out of scope unless explicitly deleted |

Table 3.1. Allocation and deallocation of different kinds of memory.

As we can see from the table, the heap is the only memory that programmers need to garbage-collect. If you write a constructor and create an object in the constructor, you must write a destructor and call the delete operation in the destructor to delete the object. If you are using a class defined by somebody else, you should not worry about garbage-collecting the objects created in the constructor. The destructor should collect the object automatically.

If you create an object in your program, you must call the delete operation in an appropriate place to delete the object. For example, assume you are writing a program to maintain a database. You create an object in a function called insertion() that adds a new data item into your database. Then you should have a function called deletion() that removes an unwanted data item from the database. In the deletion function, you should not only remove the links to the data item, but also use the delete operation to garbage-collect the memory that holds the data item. If you fail to do so, you have a memory leak that will eventually lead to failure (out of memory) of the entire system. Now consider memory deallocation in the foo() function in the Queue example. We created a stack object q1 and a heap object is created in the