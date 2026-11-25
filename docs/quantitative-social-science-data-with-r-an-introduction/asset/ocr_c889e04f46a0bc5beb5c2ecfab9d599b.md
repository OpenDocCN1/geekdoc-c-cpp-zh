Now we can do the bar plot for partyid and trust. This time, though, we specify that the second variable (trust) will provide the colours by including fill=trust within the aes() argument.

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust))
```

![](bbox=[0.25, 0.3, 0.75, 0.6])

When including trust in the UK government, what does the bar plot tell you? Apart from a few respondents saying you can always trust the UK government, it appears that large numbers of Labour Party and SNP identifiers say you can never trust the government. But the number of Conservative Party and Liberal Democrat Party identifiers who say you can never trust the government is relatively small. This is perhaps unsurprising since when the survey was administered the Conservative and Liberal Democrat coalition formed the majority in Parliament; and thus if those party's identifiers said you can never trust the government, by implication it meant the party they identify with.

Sometimes bar plots like the one we just created can be a little confusing. Instead, we might want to de-stack the colours and put them side by side for each x-axis category. We can do this by adding the option position="dodge" to the geom_bar() argument; notice the code is outside the aes() argument.

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust), position="dodge")
```