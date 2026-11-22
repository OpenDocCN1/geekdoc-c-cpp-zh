makes no guarantees about what this message will do. Some classes may create instances of a subclass, and some may return a singleton instance. It's only by convention that this gives you a new instance of the receiver.

# # Understanding Selectors

```
```objc
SEL   new = @selector(new);
SEL   set = @selector(setObject:forKey:);
```
```

From: selector.m

In C, you refer to functions by name. A function name can also be used as a pointer to that function. When you compile C code to assembly, the function becomes a label, which can be reached via a call instruction or instruction sequence.

Flow control in Objective-C is more dynamic. You can take a pointer to a method, but most of the time you want to send a specific message to an object, rather than call a specific method. If you call a specific method, you have to make absolutely certain that the receiver really is the class that you expect.

In C, you will often use function pointers as arguments to other functions. The called function will then call the one that is passed to it. A common example of this is the qsort() function in the C standard library. This sorts