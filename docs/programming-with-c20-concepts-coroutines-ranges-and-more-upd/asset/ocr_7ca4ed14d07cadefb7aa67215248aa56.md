```
return std::format_to(ctx.out(),
            "{:{10} {:>8.2f} {:>6.2f} {:.2f}%",
            index.name(),
            index.points(),
            index.pointsDiff(),
            index.pointsPercent()));
        }
    };
```

Now, we must pass empty curly braces and a `StockIndex` object to `std::format`. Very much like `iostream` before, we have now a reusable and consistent way of formatting our stock-index data.

```
for (const auto& index : GetIndices()) {
    std::cout << std::format("{}\n", index);
}
```

Now, are you curious whether we can do better than with iostream? As an observant reader, you have spotted the parse method I did not get into so far.

# 5.3.2 Parsing a custom format specifier

The parse method gives us great fine control of the desired output. Suppose we want more than just printing all the information in a stock index for this exercise. We like to have the following options:

+   - Printing the entire information as before, using empty curly braces.
+   - Printing the entire information as before, but with a plus sign before the points and percentage difference, using p as a format specifier.
+   - Printing the name of the index and the current points, using s as a format specifier.

By parsing the format specifier provided as `format_parse_context` in parse, we can change the behavior of `std::format` based on this information.

```
template<>
struct std::formatter<StockIndex> {
```