![](bbox=[0.156, 0.102, 0.597, 0.396])

This provides the same information as the previous bar plot, but perhaps in an easier-to-understand format.

We can also change the colours to shades of grey by adding the scale_fill_grey() function, because we often cannot afford to print colours in our documents. Note that we add this as a new layer and not within the geom_bar() or aes() arguments.

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust)) +
  scale_fill_grey()
```

![](bbox=[0.156, 0.642, 0.597, 0.958])