```
const auto fmt =
    std::format("{:{10} {{:>8.2{f}}})", locFloat);
return std::format_to(
    ctx.out(), fmt, index.name(), index.points()));
} else {
const auto fmt =
    std::format("{:{10} {{:>8.0{f}} {{:>{1}7.2{0}f}} "
    "{{{{:{1}.2{0}f}}%}",
    locFloat,
    plus});
return std::format_to(
    ctx.out(),
    fmt,
    index.name(),
    index.points(),
    index.pointsDiff(),
    index.pointsPercent());
}
```

Writing the custom formatter is still straightforward, just this time a bit more code. As the approach is to generate different format strings and simply call std::format_to for all the different combinations, we need to cover all that.

We can now invoke our custom formatter with L for local dependent formatting, or p to have a plus sign before the number, and s controls if the format is short.

```
for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Ls}\n", index);
}
for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Lp}\n", index);
}
```