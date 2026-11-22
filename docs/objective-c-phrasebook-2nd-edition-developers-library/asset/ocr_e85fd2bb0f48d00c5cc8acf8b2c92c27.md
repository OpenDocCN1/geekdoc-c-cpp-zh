then get an array of `addrinfo` structures back,
containing the information required to construct
a connected socket.
These are arranged in the order that the resolver
thinks is best, so you typically try each one in
turn, until you find one that works. If you have
both IPv6 and v4 connectivity, then this code
will try both if there are DNS entries pointing at
both.

# Sharing Objects Over a Network

```
NSMutableDictionary *object =
    [NSMutableDictionary new];
NSInvocation *invocation =
    [NSInvocation new];
[[conn setRootObject:object];
    [conn registerName: @"sharedDict"]]
if {
    [[NSRunLoop currentRunLoop] run];
}
```

From: doPublish.m

One of the most powerful, and most underused,
parts of Objective-C is the *distributed objects*
system. If you send a message to an object, and
the object doesn't understand how to handle
it, then it will receive a **-forwardInvocation:**
message, with an object encapsulating the
message as an argument.

Like everything else in Objective-C, you can
introspect this object. It will tell you the