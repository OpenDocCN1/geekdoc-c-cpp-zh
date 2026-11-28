19. If new fails to allocate the requested amount of memory, it throws the bad_alloc exception. In programs compiled with older compilers, new returns the value 0.

21. delete is used to deallocate memory allocated by new.

23. const int *p;

25. change(&i);

```
void exchange(int *p, int *q)
{
   int temp = *p;
   *p = *q;
   *q = temp;
}
```

+   29. A) 30
+   B) 30
+   C) 0
+   D) 0
+   E) 20
+   F) 10
+   G) 10
+   H) 20

# Chapter 11

+   1. static
+   3. static
+   5. friend
+   7. Memberwise assignment
+   9. this
+   11. postfix increment (or decrement)
+   13. has-a

+   15. copy constructor
+   overloaded = operator
+   overloaded = operator
+   copy constructor

17. Place the static keyword in the function's prototype. Calls to the function are performed by connecting the function name to the class name with the scope resolution operator.

19. In object composition, one object is a nested inside another object, which creates a has-a relationship. When a class is a friend of another class, there is no nesting. If a class A is a friend of a class B, member functions of A have access to all of B's members, including the private ones.

21. If a pointer member is used to reference dynamically allocated memory, a memberwise assignment operation will only copy the contents of the pointer, not the section of memory referenced by the pointer. This means that two objects will not exist with pointers to the same address in memory. If either object manipulates this area of memory, the changes will show up for both objects. Also, if either object frees the memory, it will no longer contain valid information for either object.