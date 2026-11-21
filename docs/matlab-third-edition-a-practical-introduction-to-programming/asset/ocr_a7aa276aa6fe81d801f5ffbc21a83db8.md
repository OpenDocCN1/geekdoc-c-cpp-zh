![](bbox=[0.105, 0.115, 0.505, 0.415])

Also, polyval can be used to extrapolate beyond the given data points. For example, to estimate the temperature at 1:00pm:
>> polyval(coefs,1)
ans =
54.6000

The better the curve fit, the more accurate these interpolated and extrapolated values will be.

Using the subplot function, we can loop to show the difference between fitting curves of degrees 1, 2, and 3 to some data. For example, the following script will accomplish this for the temperature data. (Note that the variable morex stores 100 points so the graph will be smooth.)

```
polytempsubplot.m

% Fits curves of degrees 1-3 to temperature
% data and plots in a subplot
x = 2:6;
y = [65 67 72 71 63];
morex = linspace(min(x),max(x));
for pd = 1:3
    coefs = polyfit(x,y,pd);
    curve = polyval(coefs,morex);
    subplot(1,3,pd)
    plot(x,y,'ro',morex,curve)
    xlabel('Time')
    ylabel('Temperatures')
    title(sprintf('Degree %d',pd))
    axis([1 7 60 75])
end
```

> **Note**
> This is the way mathematicians usually write a complex number; in engineering it is often written as a + bj, where j is √-1.

Executing the script
>> polytempsubplot
creates the Figure Window shown in Figure 14.4.

# 14.2 COMPLEX NUMBERS

A complex number is generally written in the form
z = a + bi
where a is called the real part of the number z, b is the imaginary part of z and i is √-1.