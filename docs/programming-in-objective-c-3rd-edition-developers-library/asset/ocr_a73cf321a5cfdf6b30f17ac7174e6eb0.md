object (from the array and through myInt2) remain valid. The system does not deallocate the memory the object used as long as it has a nonzero reference count.

If you remove the first element from the array `myArr` using the `removeObjectAtIndex:` method, you'll note that the reference count for `myInt` is automatically decremented to 1. In general, removing an object from any collection has the side effect of decrementing its reference count. This implies that the following code sequence could lead to trouble:

```
myInt = [myArr objectAtIndex: 0];
...
[myArr removeObjectAtIndex: 0]
...
```

That's because, in this case, the object referenced by `myInt` can become invalid after the `removeObjectAtIndex:` method is invoked if its reference count is decremented to 0. The solution here, of course, is to retain `myInt` after it is retrieved from the array so that it won't matter what happens to its reference from other places.

As noted, in general methods that "add" or "insert" objects typically retain those objects. That's to make sure the object stays around and doesn't get inadvertently released somewhere else. In a sense when you retain an object, you place your dibs on your object to make sure it doesn't get destroyed by somebody else.

In iOS applications, objects such as `views` (which are containers that hold graphics, images, etc. that are usually drawn on an iOS device's screen) are often added to subviews to existing views (there exists a hierarchy of views that you'll learn about more once you delve into iOS application development). This might be a typical code sequence that you would see in such an application:

```
[myView addSubview: anotherView];
[anotherView release];
```

Since the `addSubview:` method retains the view given as its argument, `anotherView` can be released without worrying about it being destroyed.

On the flip side, you can later remove that subview that you added with a method call like this:

```
[anotherView removeFromSuperview];
```

As with collections, here the view will be released once it's removed from the view hierarchy. A subsequent reference to `anotherView` may end up crashing your application if it has not been retained elsewhere by the program.

# Reference Counting and Strings

Program 17.2 shows how reference counting works for string objects.

# Program 17.2

```
// Reference counting with string objects

#import <Foundation/Foundation.h>
```