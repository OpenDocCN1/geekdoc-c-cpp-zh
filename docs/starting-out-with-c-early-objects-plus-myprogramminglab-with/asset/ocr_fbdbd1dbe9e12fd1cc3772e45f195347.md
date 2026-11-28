# Programming Challenges

# 1. Static Stack Template

In this chapter you studied `IntStack`, a class that implements a static stack of integers. Write a template that will create a static stack of any data type. Demonstrate the class with a driver program.

# 2. Dynamic Stack Template

In this chapter you studied `DynIntStack`, a class that implements a dynamic stack of integers. Write a template that will create a dynamic stack of any data type. Demonstrate the class with a driver program.

# 3. Static Queue Template

In this chapter you studied `IntQueue`, a class that implements a static queue of integers. Write a template that will create a static queue of any data type. Demonstrate the class with a driver program.

# 4. Dynamic Queue Template

In this chapter you studied `DynIntQueue`, a class that implements a dynamic queue of integers. Write a template that will create a dynamic queue of any data type. Demonstrate the class with a driver program.

# 5. Error Testing

The `DynIntStack` and `DynIntQueue` classes shown in this chapter are abstract data types using a dynamic stack and dynamic queue, respectively. The classes do not currently test for memory allocation errors. Modify the classes so they determine if new nodes cannot be created, and handle the error condition in an appropriate way. (You will need to catch the predefined exception `bad_alloc`.)

> NOTE: If you have already done Programming Challenges 2 and 4, modify the templates you created.

# 6. Dynamic String Queue

Design a class that stores strings on a dynamic queue. The strings should not be fixed in length. Demonstrate the class with a driver program.

# 7. Queue Exceptions

Modify the static queue class used in Program 18-5 as follows.

+   1. Make the `isFull` member private.
+   2. Define a queue `overflow` exception and modify `enqueue` so that it throws this exception when the queue runs out of space.
+   3. Define a queue `underflow` exception and modify `dequeue` so that it throws this exception when the queue is empty.