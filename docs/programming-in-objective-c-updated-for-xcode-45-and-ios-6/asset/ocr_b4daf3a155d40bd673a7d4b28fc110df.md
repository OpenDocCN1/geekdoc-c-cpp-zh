```
[result print];
NSLog (@"");
[result release];

[a print]; NSLog (@" -"); [b print]; NSLog (@"-----");
result = [a sub: b];
[result print];
NSLog (@"");
[result release];

[a print]; NSLog (@" *"); [b print]; NSLog (@"-----");
result = [a mul: b];
[result print];
NSLog (@"");
[result release];

... [a print]; NSLog (@" /"); [b print]; NSLog (@"-----");
result = [a div: b];
[result print];
NSLog (@"");
[result release];
[a release];
[b release];

[pool drain];

return 0;
}
```

# Program 11.1 Output

```
1/3
+
2/5
-----
11/15

1/3
.
2/5
-----
-1/15

1/3
*
2/5
-----
2/15

1/3
/
2/5
-----
5/6
```