message sends with an increment in between them.

```
@interface NotReallyAtomic : NSObject
@property int a;
@end

int add(NotReallyAtomic *obj)
{
    obj.a += 1;
}
```

From: nonatomic.m

All that atomic means, in the context of properties, is that both the set and get methods will try to acquire the same lock, when not using garbage collection, so the object will not be accidentally deallocated if you try setting it in one thread and getting it in the other thread. In garbage collected mode, and for non-object properties, the nonatomic has no meaning.

Properties can be either readwrite or readonly, indicating whether assigning to them is supported. If you define a readwrite property and are not using garbage collection, you also need to define the setter’s semantics.

There are three options for setter behavior: assign, retain, and copy. The first of these is usually only used for delegates, where retaining them would create a retain cycle. The latter two options are only valid for Objective-C objects. For all primitive C types, assign is the only