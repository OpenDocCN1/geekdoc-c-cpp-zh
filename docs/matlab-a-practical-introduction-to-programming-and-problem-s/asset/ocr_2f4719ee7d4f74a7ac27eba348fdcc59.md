Note The third argument in the call to the subplot function is a single index into the matrix created in the Figure Window; the numbering is rowwise (in contrast to the normal columnwise unwinding that MATLAB uses for matrices).

```
title('bar')
xlabel('Year')
ylabel('Population')
subplot(2,2,2)
barh(year,pop)
title('barh')
xlabel('Year')
ylabel('Population')
subplot(2,2,3)
area(year,pop)
title('area')
xlabel('Year')
ylabel('Population')
subplot(2,2,4)
stem(year,pop)
title('stem')
xlabel('Year')
ylabel('Population')
```

![](bbox=[0.3, 0.52, 0.58, 0.72])

![](bbox=[0.62, 0.52, 0.88, 0.72])

![](bbox=[0.3, 0.74, 0.58, 0.91])

![](bbox=[0.62, 0.74, 0.88, 0.91])

FIGURE 11.2 Subplot to display bar, barh, area, and stem plots