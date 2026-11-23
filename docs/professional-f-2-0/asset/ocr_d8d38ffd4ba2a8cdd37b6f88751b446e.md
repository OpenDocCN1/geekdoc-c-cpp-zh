Regardless of whether the partial-case or multi-case approach is used, the net result is a relatively easy, scalable way to parse XML documents and extract the data into strongly type domain objects for further processing.

```
let results = extract XmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

And because the results of the extracting are a sequence of strongly typed objects, we could use pattern-matching again to walk through the sequence and do something more meaningful with the objects contained therein:

![](bbox=[0.09, 0.3, 0.16, 0.36])

```
let results = extract XmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
    match r with
    | ? Ship as s ->
        Console.WriteLine("The ship {0} {1}",
            s.Name,
            if s.Jump = true
            then "is jump-capable"
            else "is slower-than-light")
    | ? Person as p ->
        Console.WriteLine("Found {0}", p.Name)
    | _ ->
        ()
```

Code snippet XMLActivePatternDemo.fs

Regardless of what work needs to be done, the active patterns feature of F# allows for some easily read and easily maintained code.

# SUMMARY

In this chapter, we have covered how you deal with XML using F# employing two of the most common methods that F# programmers will use, LINQ-to-XML and XML DOM. LINQ-to-XML approaches that eschew XPath can certainly work; however, XPath, especially if others are you are working with understand XPath, tends to produce more concise queries. Which you use is a matter of choice that is made most commonly by the group you are working with, any organizational standards you might have, or lacking any of those constrains, personal preference.