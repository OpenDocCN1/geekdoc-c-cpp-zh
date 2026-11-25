![](bbox=[0.156, 0.117, 0.742, 0.417])

We can also fill the bins with a colour using the option fill= in the geom_histogram() argument.

```
x11()
ggplot(data=simd) +
geom_histogram(mapping = aes(pct_depress), binwidth=1, fill="red")
```

![](bbox=[0.156, 0.604, 0.742, 0.896])

We can add labels to our histogram using the labs() function.