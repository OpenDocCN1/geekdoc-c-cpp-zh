# CHART STATE MANAGEMENT

View state is used by the ASP.NET page framework to automatically save the page and its control values prior to rendering the page, and state management is accomplished using view state. When an ASP.NET page is processed, the current state of the page and its controls are converted into a string and saved in the page as a hidden field with a __VIEWSTATE name. When the page is posted back to the server (such as through a postback event when a server-side control is clicked), the page parses the view state string at page initialization, and restores property information in the page.

Charts generally get their data from persisted information — for example, from a file or a database — and their state information is not necessarily stored in the view state string. By default, the Chart control does not use view state. Its EnableViewState property is set to false.

However, there are situations when using the view state provides better performance. If you expect many postbacks to the page with a chart, and the chart data is expensive to reproduce, using the view state can help you to be frugal with system resources and provide a better response time. Also, you can benefit from state management when you create the chart information on-the-fly.

When using state management, you should consider the increase in the amount of data sent from the server to the client. Using state management on appearance settings causes a relatively small increase in network traffic, while using state management on several hundred or thousand data points causes a large increase in network traffic.

This section examines a few chart samples to demonstrate state management.

# Saving Chart State

When you work with chart data that is expensive to produce (or unrepeatable) and you expect postbacks to the chart page, one possible way to persist the data between postbacks is enabling chart state management. There is a sample in the PetShop.Charts project representing this scenario.

The BasicChartStateManagement.aspx page generates a random series in the Page_Load method, as shown in Figure 16-10.

![](bbox=[0.47, 0.52, 0.88, 0.75])

FIGURE 16-10: Random series on the BasicChartState Management.aspx page

The page contains two checkboxes that allow you to add or remove an upper and a lower bounding spline series to the chart as soon as you check or uncheck them. Every time you change the Checked property of any checkbox control, a postback occurs. If you cannot save the state of the chart between postbacks, you lose the random series generated in the Page_Load method.

Listing 16-11 shows the code-behind file for the page that allows you to store series information in the page's view state.