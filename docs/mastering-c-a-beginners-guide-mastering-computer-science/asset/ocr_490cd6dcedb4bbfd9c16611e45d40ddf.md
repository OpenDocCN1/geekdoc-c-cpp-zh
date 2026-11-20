```
Console.WriteLine("Dynamic typing: {0}",
    d.Count);
}
```

If we operate this example by giving an int array:

```
ExamplePrintCount(new int[20]);
```

What do you imagine about the result?

Suppose you guessed that first Console.WriteLine() will output 2, and that we'll get RuntimeBinderException in the second one, you thought it is fitting.