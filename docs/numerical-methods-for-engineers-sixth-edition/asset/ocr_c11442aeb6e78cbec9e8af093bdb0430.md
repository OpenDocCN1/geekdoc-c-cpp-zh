generate a series of (pseudo)random numbers with the rand function. Either a uniform or normal distribution is available:

```
rand('normal')
n = 0 : 5 : 1000 ;
```

(Did you forget the : !!!)

```
num = rand(size(n)) ;
```

You probably understand why using the semicolon at the end of the commands above is important, especially if you neglected to do so.

If you would like to see a plot of noise, try

```
plot(num)
```

These are supposed to be normally distributed numbers with a mean of zero and variance (and standard deviation) of one. Check by

```
mean(num)
```

and

```
std(num)
```

No one is perfect! You can find minimum and maximum values,

```
min(num)
max(num)
```

There is a convenient function for plotting a histogram of the data:

```
hist(num,20)
```

where 20 is the number of bins.

If you would like to fit a polynomial to some data by least squares, you can use the polyfit function. Try the following example:

```
t = 0 : 5
y = [ -0.45 0.56 2.34 5.6 9.45 24.59 ]
coef = polyfit( t, y, 3 )
```

The values in coef are the fitted polynomial coefficients. To generate the computed value of y,

```
yc = polyval( coef,t )
```

and to plot the data versus the fitted curve,

```
plot( t,yc,t,y,'o' )
```

The plot of the continuous curve is piecewise linear; therefore, it does not look very smooth. Improve this as follows:

```
t1 = [ 0 : 0.05 : 5 ] ;
yc = polyval( coef, t1)
plot(t1, yc, t, y, 'o')
```