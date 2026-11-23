```
()
else
m_range <= newVal
()
```

# Code Snippet SilverlightEvents.fs

To complete the application, wire up the model to the chart. Add a slider and buttons and add event handlers to trigger the model to generate new data. The sample code downloadable from the book's site at www.wrox.com will produce the graph seen in Figure 22-7.

```
static member WireUpMovingAverageChart (container:UserControl) =
let chart = Chart:DowntimeAverageChart container.FindName("ChartMovingAverage*")
let slider : Slider = downtime container.FindName("sliderMovingAverage*")
let model = new MovingAverageModel(chart, slider)
model.Init()
let buttonNewData : Button = downtime container.FindName("buttonNewData")
buttonNewData.Click.Add(fun _ -> model.Init())
slider.MouseLeftButtonUp.Add(fun _ -> model.UpdateSeries())
slider.ValueChanged.Add(fun(callback) -> model.UpdateMovingAverage(callback))
()
```

# Code Snippet SilverlightEvents.fs

![](bbox=[0.15, 0.55, 0.92, 0.8])

# FIGURE 22-7

This example generates the data randomly. For a true application, the next step would be to add a server-side component using RIA Services or another Silverlight-accessible service. Silverlight has the capability to consume restful services, WCF, Web services, and more. By placing the data source on the server, the data can be controlled and protected. Perhaps the service may require a monthly