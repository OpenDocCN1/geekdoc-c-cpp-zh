marked for release. After the old value is released, the new one is retained and stored in the str field. The Message expression

```
str = [a retain];
```

takes advantage of the fact that the retain method returns its receiver.

Note If the str variable is nil, that's not a problem. The Objective-C runtime initializes all instance variables to nil, and it's okay to send a message to nil.

The dealloc method is not new; you encountered it in Chapter 15, "Numbers, Strings, and Collections," with your AddressBook and AddressCard classes. Overriding dealloc provides a tidy way for you to dispose of the last object your str instance variable references when its memory is to be released (that is, when its reference count becomes 0). In such a case, the system calls the dealloc method, which is inherited from NSObject and which you normally don't want to override. In the case of objects you re-retain, allocate with alloc, or copy (with one of the copy methods discussed in the next chapter) inside your methods, you might need to override dealloc so that you get a chance to free them up. The statements

```
[str release];
```

```
(super dealloc);
```

first release the str instance variable and then call the parent's dealloc method to finish the job.

The NSLog call was placed inside the dealloc method to display a message when it is called. We did this just to verify that the class object is deallocated properly when the autorelease pool is released.

You might have spotted one last pitfall with the setter method setStr:. Take another look at Program 17.5. Suppose that mystr were a mutable string instead of an immutable one, and further suppose that one or more characters in mystr were changed after invoking setStr:. Changes to the string referenced by mystr would also affect the string referenced by the instance variable because they reference the same object. Re-read that last sentence to make sure you understand that point. Also realize that setting mystr to a completely new string object does not cause this problem. The problem occurs only if one or more characters of the string are modified in some way.

The solution to this particular problem is to make a new copy of the string inside the setter if you want to protect it and make it completely independent of the setter's argument. This is why you chose to make a copy of the name and email members in the setName: and setEmail: AddressCard methods in Chapter 15.