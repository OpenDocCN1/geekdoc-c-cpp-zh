```
def percent(n):
    # Show number in percent format.
    return f'{n: .2%}'
```

![](bbox=[0.2, 0.16, 0.56, 0.4])

With this longer syntax, you could pass in more information too. For example, you may default to a right-aligned format within a certain width (say 15 characters) so all numbers came out right-aligned to the same width. Figure 5-14 shows this variation on the two functions.

![](bbox=[0.2, 0.53, 0.75, 0.72])

In Figure 5-14, the second parameter is optional and defaults to 15 if omitted. So if you call it like this:

```
print(currency(9999))
```