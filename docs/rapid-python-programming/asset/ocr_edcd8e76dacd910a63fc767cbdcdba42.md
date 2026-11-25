```
```python
ax1.plot(date,low)
ax1.plot(date,closep)
ax1.xaxis.set_major_locator(mticker.MaxNLocator(10)) #max10days
ax1.xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m-%d'))
for label in ax1.xaxis.get_ticklabels():
    label.set_rotation(45)
plt.show()
gData(mystock)
```
```

# Figure 0.1:

Matplot Graph

![](bbox=[0.118, 0.362, 0.882, 0.767])

Matplotlib is an extremely powerful tool and has the ability to do candlestick charts and various other charts. However if you plan on putting this on the web Javascript might work better for real time charting. Morningstar.com and Bloomberg both provide API's for metrics and analysis.