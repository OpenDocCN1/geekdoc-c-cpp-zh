When you send a -respondsToSelector:
message to a proxy, it will test whether the real
object has a method for that selector. The object
wrapped by the proxy might be yet another
proxy, which will then forward the request.
You can also test for protocol conformance by
sending a -conformsToProtocol: message to a
sending class. Note that this only tests whether the class
was declared as adopting the protocol. Classes
can adopt protocols without implementing all
of their methods (although they shouldn't),
but more commonly classes can implement all
the methods in a protocol without explicitly
conforming to the protocol.

# Forwarding Messages

```
@interface Facade : NSObject
{
    id delegate;
}
@end

@implementation Facade
- (id)forwardingTargetForSelector: (SEL)aSel
{
    return delegate;
}

- (void)forwardInvocation: (NSInvocation*)anInv
{
    [anInv invokeWithTarget: delegate];
}
@end
```