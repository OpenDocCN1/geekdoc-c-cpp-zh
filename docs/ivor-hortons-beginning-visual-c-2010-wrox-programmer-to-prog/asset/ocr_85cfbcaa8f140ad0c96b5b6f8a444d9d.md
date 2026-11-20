chaos will surely ensue. Of course, the same problem arises if motto2 is deleted; motto1 would then contain a member pointing to a nonexistent string.

The solution is to supply a class copy constructor to replace the default version. You could implement this in the public section of the class as follows:

```
```cpp
CMessage( const CMessage& aMess )
{
    size_t len = strlen(aMess.pmessage)+1;
    pmessage = new char[len];
    strcpy_s(pmessage, len, aMess.pmessage);
}
```
```

Remember from the previous chapter that, to avoid an infinite spiral of calls to the copy constructor, the parameter must be specified as a const reference. This copy constructor first allocates enough memory to hold the string in the object aMess, storing the address in the data member of the new object, and then copies the text string from the initializing object. Now, the new object will be identical to, but quite independent of, the old one.

Just because you don't initialize one CMessage class object with another, don't think that you're safe and need not bother with the copy constructor. Another monster lurks in the free store that can emerge to bite you when you least expect it. Consider the following statements:

```
```cpp
CMessage thought( "Eye awl weighs yews my spell chequer.*" );
DisplayMessage(thought); // Call a function to output a message
```
```

where the function DisplayMessage() is defined as:

```
```cpp
void DisplayMessage(CMessage localMsg)
{
    cout << endl << "The message is: " << localMsg.ShowIt();
    return;
}
```
```

Looks simple enough, doesn't it? What could be wrong with that? A catastrophic error, that's what! What the function DisplayMessage() does is actually irrelevant. The problem lies with the parameter. The parameter is a CMessage object, so the argument in a call is passed by value. With the default copy constructor, the sequence of events is as follows:

+   1. The object thought is created with the space for the message “Eye awl weighs yews my spell chequer” allocated in the free store.

+   2. The function DisplayMessage() is called and, because the argument is passed by value, a copy, localMsg, is made using the default copy constructor. Now, the pointer in the copy points to the same string in the free store as the original object.

+   3. At the end of the function, the local object goes out of scope, so the destructor for the CMessage class is called. This deletes the local object (the copy) by deleting the memory pointed to by the pointer pmessage.