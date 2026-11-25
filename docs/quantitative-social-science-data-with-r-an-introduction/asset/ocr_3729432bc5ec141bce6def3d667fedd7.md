![](bbox=[0.18, 0.11, 0.62, 0.39])

We often see during US presidential elections that respondents who have more negative views of the economy rate higher or prefer the non-incumbent candidate or party. We see that most respondents who felt the economy had got much better over the past year had the coolest feelings towards Trump, while individuals who thought the economy had gotten much worse had the warmest feelings towards Trump.

Wall with Mexico. Trump's pledge to build a wall with Mexico to keep out immigrants and drugs was one of the more defensible aspects of his campaign. Therefore, we should expect that respondents' who favoured the wall will have the warmest feelings towards Trump.

```
nes2 <- subset(nes, !is.na(trump) & !is.na(wall))
p7 <- ggplot(data=nes2) +
geom_histogram(mapping=aes(trump, fill=wall), binwidth=10)
x11()
p7
```

![](bbox=[0.18, 0.73, 0.62, 0.95])