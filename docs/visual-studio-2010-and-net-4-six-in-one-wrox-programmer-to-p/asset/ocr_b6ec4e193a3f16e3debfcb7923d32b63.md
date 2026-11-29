When you comment out this line and run the sample, no postback happens, because setting PostBackValue triggers rendering postback scripts.

So, when the user clicks a data point, the Chart1_Click event handler method is invoked as a result of the asynchronous postback. It obtains the PostBackValue sent by Chart1 as a property of its ImageMapEventArgs parameter. Chart1_Click splits this value into two parts that will be used as input parameters for the query being carried out as the data source of Chart2. After binding the query results to Chart2, the foreach cycle sets up the series' properties.

This kind of master-detail chart solution is very powerful. If it takes time (let's say a few seconds) while the second chart gets updated, you can use an Ajax UpdateProgress control. While the chart is being updated, the user is not prevented from examining the first chart. Of course, you can use any controls instead of the second chart, and with this mechanism, you can also cascade more controls in a master-detail scenario.

# Real Time Charts

The asynchronous nature of Ajax is a great candidate for displaying real-time charts where data is queried periodically, and a chart is updated with the new data regularly. The AjaxRealTimeSample page of the PetShopCharts project demonstrates this scenario.

The page contains a chart that displays real-time stock exchange data of fictitious indexes so that the information is refreshed every second. Figure 16-17 shows the chart after several asynchronous refreshes.

![](bbox=[0.14, 0.54, 0.8, 0.89])

FIGURE 16-17: Real-time chart after several refreshes