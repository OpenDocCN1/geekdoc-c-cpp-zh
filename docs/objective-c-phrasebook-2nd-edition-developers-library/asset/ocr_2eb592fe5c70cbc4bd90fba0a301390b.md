relations with the @"father.mother" key path,
and so on.

Key paths are used a lot with Cocoa bindings.
These are generic controller classes that connect
models to views.

# # Observing Keys

```
5   + (void)observeValueForKeyPath:
6       (NSString *)keyPath
7       ofObject:(id)object
8       change:(NSDictionary *)change
9       context:(void *)context
10  {
11      NSLog(@"%@ %@ is now %@", object, keyPath,
12          [change objectForKey: NSKeyValueChangeNewKey
13          ]);
14  }
15  + (void)watchChange
16  {
17      NSMutableDictionary *dict =
18      [NSMutableDictionary new];
19      [dict addObserver: self
20          forKeyPath: @"@key*"
21          options:
22          NSKeyValueObservingOptionNew
23          context: NULL];
24      [dict setObject: @"set as object"
25          forKey: @"@keyA"];
26      [dict removeObserver: self
27          forKeyPath: @"@keyA"];
28  }
```

From: kvo.m

Having a uniform mechanism for setting and