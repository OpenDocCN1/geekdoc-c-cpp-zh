myRectangle object's length variable. Figure 13-11 shows the state of the myRectangle object after these statements have executed.

# Figure 13-11

![](bbox=[0.283, 0.178, 0.716, 0.283])

Class object pointers can be used to dynamically allocate objects. The following code shows an example.

```
1 // Define a Rectangle pointer.
2 Rectangle *rectPtr;
3
4 // Dynamically allocate a Rectangle object.
5 rectPtr = new Rectangle;
6
7 // Store values in the object's width and length.
8 rectPtr->setWidth(10.0);
9 rectPtr->setLength(15.0);
10
11 // Delete the object from memory.
12 delete rectPtr;
13 rectPtr = 0;
```

Line 2 defines rectPtr as a Rectangle pointer. Line 5 uses the new operator to dynamically allocate a Rectangle object and assign its address to rectPtr. Lines 8 and 9 store values in the dynamically allocated object's width and length variables. Figure 13-12 shows the state of the dynamically allocated object after these statements have executed.

# Figure 13-12

![](bbox=[0.283, 0.675, 0.716, 0.78])

Line 12 deletes the object from memory and line 13 stores the address 0 in rectPtr. Recall from Chapter 9 that this prevents code from inadvertently using the pointer to access the area of memory that has been freed. It also prevents errors from occurring if delete is accidentally called on the pointer again.

Program 13-3 is a modification of Program 13-2. In this program, kitchen, bedroom, and den are Rectangle pointers. They are used to dynamically allocate Rectangle objects. The output is the same as Program 13-2.