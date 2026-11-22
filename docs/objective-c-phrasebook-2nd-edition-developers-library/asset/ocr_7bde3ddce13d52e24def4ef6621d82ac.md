# # Using Protocols

Like classes, protocols in Objective-C are objects. The behavior of protocols was one of the things that Apple changed with the modern runtime. Previously, protocols were considered equivalent if they had the same name. This meant that if you had two protocols with the same name declared in different libraries, you couldn't tell which of them an object implemented. More importantly, you couldn't look up a protocol and see what methods it required.

With Objective-C 2, protocols are now unique. You can now get a protocol by name and inspect it. This sometimes worked with the old model, but it depended on whether the compiler had already emitted a full definition of it.

You can get a reference to a protocol with the @protocol() keyword. The main reason for doing this is to test protocol conformance.

```
if (![delegate conformsToProtocol: @protocol(
    DelegateProtocol)])
{
    testIndividualMethods = NO;
}
```

You might use something like this snippet in a method that sets a delegate. If the delegate conforms to the protocol, it is guaranteed to implement all of the methods in that protocol,