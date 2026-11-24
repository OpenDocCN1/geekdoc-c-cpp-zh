```
[myA setStr: myStr];
NSLog (@"myStr retain count: %x, [myStr retainCount]);

[pool drain];
return 0;
}
```

# Program 17.5 Output

```
myStr retain count: 1
myStr retain count: 2
ClassA dealloc
```

The setStr: method first takes whatever is currently stored in the str instance variable and autoreleases it. That is, it makes it available for later release. This is important if the method might be called many times throughout the execution of a program to set the same instance variable to different values. Each time a new value is stored, the old value should be marked for release. After the old value is autoreleased, the new one is retained and stored in the str field. The message expression

```
str = [s retain];
```

takes advantage of the fact that the retain method returns its receiver.

The dealloc method is not new; you encountered it in Chapter 15, “Numbers, Strings, and Collections,” with your AddressBook and AddressCard classes. Overriding dealloc provides a tidy way for you to dispose of the last object your str instance variable references when its memory is to be released (that is, when its reference count becomes 0). In such a case, the system calls the dealloc method, which is inherited from NSObject. In the case of objects you retain, allocate with alloc, or copy (with one of the copy methods discussed in the next chapter) inside your methods, you might need to override dealloc so that you get a chance to free them up. The statements

```
[str release];
[super dealloc];
```

first release the str instance variable and then call the parent’s dealloc method to finish the job.

The NSLog call was placed inside the dealloc method to display a message when it is called. We did this just to verify that the ClassA object is deallocated properly when the autorelease pool is released.

You might have spotted one last pitfall with the setter method setStr:. Take another look at Program 17.5. Suppose that one or more characters in myStr were changed after invoking setStr. Changes to the string referenced by myStr would also affect the string