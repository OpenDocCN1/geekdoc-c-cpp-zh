```
self.items = theItems;
}
```

```
// Insert new text into the string
// (void)insertText:(NSString *)text
{
if ([string string isKindOfClass:[NSMutableString class]);
[string appendString:text];
[self update];
}
}
```

```
// Delete one character
// (void)deleteBackward
{
// Super caution, even if hasText reports YES
if ([string])
{
string = [NSMutableString string];
return;
}
}
if ([string.length])
return;
}
// Remove a character
(string deleteCharactersInRange:NSMakeRange([string.length - 1, 1]));
[self update];
}
```

```
// When becoming first responder, send out a notification to that effect.
// Can be used to add a Done button in the navigation bar
// (BOOL)becomeFirstResponder
{
BOOL result = [super becomeFirstResponder];
if (result)
{
[[NSNotificationCenter defaultCenter]
postNotification:[NSNotification notificationWithName:
@"KeyInputToolbarDidBecomeFirstResponder" object:nil]];
}
return result;
}
```

```
- (BOOL)canBecomeFirstResponder
{
return YES;
}
```

```
- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event;
```