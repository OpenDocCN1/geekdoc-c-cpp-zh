```
NSDictionary *appDictionary = [[NSDictionary alloc]
initWithObjectsAndKeys:
@"€", @"Europe", @"£", @"England", nil];
```

This creates a dictionary for me with two keys, Europe and England. (To get the currency symbols as I did, in Xcode choose Edit:Special Characters or press %-Option-T.)

initWithObjectsAndKeys: takes an alternating sequence of objects and keys, terminated by a nil value (as you can probably guess, just as with an array, you can’t store a nil value in an NSDictionary).

I want to point out that the order is objects and keys. I can’t begin to tell you how often I get that backward.

This step creates the dictionary that you see in Figure 15-2.

| appDictionary |
|---|
| Key | Value |
| Europe | € |
| England | £ |

To look up the value for a key in a dictionary, you send the objectForKey: message:

```
NSLog(@"The currency symbol for the euro is %@",
[appDictionary objectForKey:@"Europe"]);
```

In this case, I am using the key Europe to look up the currency symbol in the appDictionary. Lo and behold, what I get is this:

> The currency symbol for the euro is €

You can imagine using this quite a bit in applications like this one, as well as for other things. By the way, if no key exists, for Antarctica for example, objectForKey: returns nil, which gives me the opportunity to respond to the user or do whatever I might want to about it.

On Mac OS X 10.5 and later, NSDictionary supports fast enumeration just like its cousin NSArray. As I point out, a dictionary is very similar to an array with obviously some extra stuff. You can, for example, iterate through a dictionary by using the for construct to go through the keys of a dictionary.