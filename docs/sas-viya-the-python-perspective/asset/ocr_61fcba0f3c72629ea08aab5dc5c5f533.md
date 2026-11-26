![](bbox=[0.1, 0.04, 0.94, 0.63])

Compared to the previous graph, the nicebinning option allows bounds only at a step size of 100, which is determined automatically by the range of the variable Purchase_3mon. Sometimes you need to increase the number of bins when you use the nicebinning option to get a better understanding of the data. In this example, let us change the number of bins from 10 to 25.

```
In [22]: result= organics.histogram(
    ...:     reqpacks=[('nicebinning':True, 'nbins':25)],
    ...:     inputs=['Purchase_3mon']
    ...: )
```

```
In [23]: p = Bar(result['BinDetails'], 'MidPoint',
values='Percent',
```