versicolor 0.546461
versicolor 0.663999
versicolor 0.786668
versicolor 1.000000 , Pearson Correlation
Coefficients for DATA.IRIS

Variable sepal_length sepal_width petal_length
species virginica sepal_length 1.000000 0.457228 0.8...
virginica sepal_width 0.457228 1.000000 0.4...
virginica petal_length 0.864225 0.401045 1.00
virginica petal_width 0.281108 0.537728 0.32
petal_width
virginica 0.281108
virginica 0.537728
virginica 0.322108
virginica 1.000000 ]

In the preceding code, you see that we now have a list of DataFrames that correspond to the Correlation tables. You can use the concat function in SWAT to combine the Correlation tables into a single DataFrame.

```
In [113]: swat.concat(grpcorr.get_tables('Correlation'))
Out[113]:
Pearson Correlation Coefficients for DATA.IRIS
```

Variable sepal_length sepal_width petal_length
species setosa sepal_length 1.000000 0.746780 0.2...
setosa sepal_width 0.746780 1.000000 0.17...
setosa petal_length 0.263874 0.176695 1.00
setosa petal_width 0.279092 0.279973 0.30
versicolor sepal_length 1.000000 0.525911 0.75
versicolor sepal_width 0.525911 1.000000 0.56
versicolor petal_length 0.754049 0.560522 1.00
versicolor petal_width 0.546461 0.663999 0.78
virginica sepal_length 1.000000 0.457228 0.86
virginica sepal_width 0.457228 1.000000 0.40
virginica petal_length 0.864225 0.401045 1.00
virginica petal_width 0.281108 0.537728 0.32
petal_width