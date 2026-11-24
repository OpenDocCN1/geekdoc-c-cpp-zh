# 180 Chapter 8 Inheritance

when used inside a method invokes the release method that is defined in (or inherited
by) the parent class. The method is invoked on the receiver of the message—in other
words, on self.

Therefore, the strategy for overriding the dealloc method for your Rectangle class is
to first release the memory taken up by your origin and then invoke the dealloc
method from the parent class to complete the job. This releases the memory taken up by
the Rectangle object itself. Here is the new method:

```
-(id) dealloc
{
    if (origin)
        [origin release];

    return [super dealloc];
}
```

The dealloc method is defined to return a value of type id. You know this by looking
inside the header file <NSObject.h> where it is declared. Inside the dealloc method, a
test is made to see if origin is nonzero before releasing it. The origin of the rectangle
possibly was never set; in this case, it has its default value of zero. Then we invoke the
dealloc method from the parent class, which is the same method the Rectangle class
would have inherited if it had not been overridden.

You can also write the dealloc method more simply as

```
-(id) dealloc
{
    [origin release];

    return [super dealloc];
}
```

because it's okay to send a message to a nil object. Also, you're careful to release origin
and not dealloc it here. If no one else is using the origin, the release will end up invok-
ing the dealloc method on the origin anyway to free up its space.

With your new method, you now have to release just the rectangles that you allocate,
without having to worry about the XYPoint objects they contain. The two release mes-
sages shown in Program 8.5 will now suffice to release all the objects you allocated in the
program, including the XYPoint object that setOrigin: creates:

```
[myRect release];
[myPoint release];
```

One issue remains. If you set the origin of a single Rectangle object to different values
during the execution of your program, you must release the memory taken up by the old
origin before you allocate and assign the new one. For example, consider the following
code sequence:

```
myRect.origin = startPoint;
...
```