I know that the task is trivial. However, one thing often bothered me in the past, the duplication of the EURO sign. Luckily std::format takes care of this as well. Did you notice that I never told you why the format specifier starts with a colon? What can be before the colon? An argument index is the answer. We are no longer bound to provide the arguments in the same order as the format string lists them. We can mix and, more importantly, reuse them! Have a look at how that changes our former implementation:

```
```cpp
for(const auto& share : GetShares()) {
    std::cout << std::format(
        "{1:10} {2:>8.2f} {0} {3:>8.2f} {0}\n",
        "€",
        share.name(),
        share.price(),
        share.priceDelta());
}
```
```

We can see that I reused the argument as index 0, the EURO sign, for the price as well as the price delta. I also made the EURO sign the first argument and added the matching indices to the other format specifiers.

Now, as soon as we start using an argument index for only one of the format specifiers, we need to provide argument indices for all the format specifiers. It makes sense, I think. We're telling the library to do something out of order. It is only fair to be responsible for the full order.

# ## 5.5 Using a custom buffer

With both iostream and printf, one option was to write a formatted string into an existing buffer. Special types like std::stringstream or snprintf do the job for these formatting options.

# ## 5.5.1 Formatting into a dynamically sized buffer

With std::format, there is a std::format_to which allows us to format a string directly into a dynamic buffer, for example, a std::vector: