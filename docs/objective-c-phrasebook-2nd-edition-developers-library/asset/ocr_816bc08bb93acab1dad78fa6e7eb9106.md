The options: parameter in the method for adding the observer is a bitfield. You can request just the new value, just the old value, or both. You can also request notifications both before and after the change.
This lets you easily perform tasks such as recording the changes made to an object, which is helpful for implementing undo support. If your model objects are KVO compliant, you can get notifications of every change, save the old value, and then revert it (using KVC) later. The logic for implementing undo like this can be completely decoupled from the implementation details of your model objects.

# Ensuring KVO Compliance

```
{self setValue: @"42"
       forKey: @"aKey"}];
self.foo = 12;
{self willChangeValueForKey: @"aKey"];
aKey = 47;
{self didChangeValueForKey: @"aKey"];
```

From: kvo2.m

KVO, like the rest of Objective-C, is not magic. If you set a key using the KVC accessors, it's trivial for notifications to be sent to observers. What happens if you set an instance variable directly? Unfortunately, the answer is quite simple: Nothing. Setting an instance variable directly is just a