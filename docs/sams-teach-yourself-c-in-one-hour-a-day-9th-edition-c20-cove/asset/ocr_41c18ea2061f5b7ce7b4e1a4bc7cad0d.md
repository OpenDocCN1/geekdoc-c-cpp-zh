```
class MyBuffer
{
    // pick implementation from Listing 9.9
};
MyBuffer Copy(MyBuffer& source) // function
{
    MyBuffer copyForReturn(source.bufLength); // create copy
    return copyForReturn; // return by value invokes copy constructor
}
int main()
{
    MyBuffer buf1(5);
    MyBuffer buf2(Copy(buf1)); // invokes 2x copy constructor
    return 0;
}
```

As the comment indicates, in the instantiation of `buf2`, the copy constructor is invoked twice, and thus a deep copy is performed twice because of the call to the function `Copy(buf1)`, which returns `MyBuffer` by value. However, the value that is returned is very temporary and is not available outside this expression. So, the copy constructor that is invoked in good faith by the C++ compiler is a burden on performance. This impact becomes significant if the class contains objects of great size.

To avoid such a performance bottleneck, C++ introduced the *move constructor* in addition to the copy constructor in C++11. The syntax of a move constructor is

```
// move constructor
MyBuffer(MyBuffer&& moveSource)
{
    if(moveSource.myNums != NULL)
    {
        myNums = moveSource.myNums; // take ownership i.e. ‘move’
        moveSource.myNums = NULL; // set the move source to NULL
    }
}
```

When a move constructor is programmed, the compiler automatically opts to “move” the temporary resource and hence avoid a deep-copy step. With the move constructor implemented, the comment should be appropriately changed to the following:

```
MyBuffer buf2(Copy(buf1)); // invokes 1x copy, 1x move constructor
```

The move constructor is usually implemented with the move assignment operator, which is discussed in greater detail in Lesson 12. Listing 12.12 shows a better version of the class `MyBuffer` that implements the move constructor and the move assignment operator.