```
// display initial List
Console.Write("items contains:");
foreach (var item in items)
    Console.Write(" {0}", item);
}
Console.WriteLine(); // output end of line
```

```
// convert to uppercase, select those starting with "R" and sort
var startsWithR =
    from item in items
    let uppercaseString = item.ToUpper()
    where uppercaseString.StartsWith("R")
    orderby uppercaseString
    select uppercaseString;
```

```
// display query results
Console.Write("results of query startsWithR:");
foreach (var item in startsWithR)
    Console.Write(" {0}", item);
}
Console.WriteLine(); // output end of line
```

```
items.Add("Ruby"); // add "Ruby" to the end of the List
items.Add("SaFFron"); // add "SaFFron" to the end of the List
```

```
// display initial List
Console.Write("items contains:");
foreach (var item in items)
    Console.Write(" {0}", item);
}
Console.WriteLine(); // output end of line
```

```
// display updated query results
Console.Write("results of query startsWithR:");
foreach (var item in startsWithR)
    Console.Write(" {0}", item);
}
Console.WriteLine(); // output end of line
```

items contains: aQua Rust yEllow eD
results of query startsWithR: RED RUST
items contains: aQua Rust yELloW eD ruby SaFFron
results of query startsWithR: RED RUBY RUST