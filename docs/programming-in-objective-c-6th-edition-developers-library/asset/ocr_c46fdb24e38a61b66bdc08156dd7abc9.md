```
if (property != newValue) {
[property release];
property = [newValue retain];
}
```