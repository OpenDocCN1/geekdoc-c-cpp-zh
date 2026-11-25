![](bbox=[0.19, 0.11, 0.79, 0.39])

This histogram looks exactly like what we expected: Democrats overwhelmingly have cooler feelings towards Trump than Republicans. There is not a perfect relationship since there are strong Republicans in the lowest bar and a few strong Democrats in the upper bar, but it is nevertheless a strong relationship.

Political ideology. We should expect that political ideology looks similar to partisan identification in our histogram.

```
nes2 <- subset(nes, !is.na(trump) & !is.na(ideology))
p4 <- ggplot(data=nes2) +
geom_histogram(mapping=aes(trump, fill=ideology), binwidth=10)
x11()
p4
```

![](bbox=[0.19, 0.67, 0.79, 0.95])