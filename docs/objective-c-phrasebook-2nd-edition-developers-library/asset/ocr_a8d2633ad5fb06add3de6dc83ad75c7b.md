# Avoiding Retain Cycles

```
~ (void)setDelegate: (id)aDelegate
{
    delegate = aDelegate;
}
```

From: ivar.m

The problem with pure reference counting is that it doesn't detect cycles. If you have two objects that retain references to each other, then neither will ever be freed.

In general, this is not a major problem. Objective-C data structures tend to be acyclic, but there are some common cases where cycles are inevitable. The most common case is the delegation pattern. In this pattern, an object typically implements some mechanisms and delegates policy to another object. Most of AppKit works in this way.

The delegate needs a reference to the object, and the object needs a reference to its delegate. This immediately creates a cycle. The common idiom that addresses this problem is that objects do not retain their delegates. If you pass an object as an argument to a `-setDelegate:` method, you need to make sure that some other object holds a reference to it, or it will be deleted prematurely.