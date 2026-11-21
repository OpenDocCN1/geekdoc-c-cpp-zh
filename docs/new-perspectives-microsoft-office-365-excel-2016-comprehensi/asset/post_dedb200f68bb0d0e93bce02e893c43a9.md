
## Editing a Chart Data Source

Excel automates most of the process of creating and formatting a chart. However, sometimes the rendered chart does not appear the way you expected. One situation where this happens is when the selected cells contain numbers you want to treat as categories but Excel treats them as a data series. When this happens, you can modify the data source to specify exactly which ranges should be treated as category values and which ranges should be treated as data values.

## Modifying a Chart's Data Source

- Click the chart to select it.
- On the Chart Tools Design tab, in the Data group, click the Select Data button.
- In the Legend Entries (Series) section of the Select Data Source dialog box, click the Add button to add another data series to the chart, or click the Remove button to remove a data series from the chart.
- Click the Edit button in the Horizontal (Category) Axis Labels section to select the category values for the chart.

The Projected Gross Income worksheet contains a table that projects the company's gross income for the next 10 years. Haywood wants you to create a simple line chart of this data.

- 1. Go to the Projected Gross Income worksheet, and then select the range A4:B14.
- 2. On the ribbon, click the Insert tab.
- 3. In the Charts group, click the Insert Line or Area Chart button.
- 4. In the 2-D Line charts section, click the Line subtype (the first subtype in the first row) to create a 2-D line chart.
- 5. Move the chart over the range D2:J14. See Figure 4-33.

### Figure 4-33 Line chart with Year treated as a data series

![](img/bfb362756a85d7209eea121a5a434438_269_0.png)

The line chart is incorrect because the Year values from the range A5:A14 are treated as another data series rather than category values. The line chart actually doesn't even have category values; the values are charted sequentially from the first value to the tenth. You can correct this problem from the Select Data dialog box by identifying the data series and category values to use in the chart.

## To edit the chart's data source:

- 1. On the Chart Tools Design tab, in the Data group, click the **Select Data** button. The Select Data Source dialog box opens. Note that Year is selected as a legend entry and the category values are simply the numbers 1 through 10. See Figure 4-34.

### Figure 4-34 Select Data Source dialog box

![](img/bfb362756a85d7209eea121a5a434438_270_0.png)

**TIP**
To organize a data series in rows, click the Switch Row/Column button.

Make sure you insert a completely new range for the category values rather than simply adding to the category values already in use.

- 2. With Year selected (highlighted in gray) in the list of legend entries, click the **Remove** button. Year is removed from the line chart.

- 3. Click the **Edit** button for the Horizontal (Category) Axis Labels. The Axis Labels dialog box opens. You'll specify that Year should be used as the category values.

- 4. Select the range **A5:A14** containing the years as the axis label range, and then click the **OK** button. The Year values now appear in the list of Horizontal (Category) Axis Labels.

- 5. Click the **OK** button to close the Select Data Source dialog box. The line chart now displays Year as the category values and Gross Income as the only data series. See Figure 4-35.

### Figure 4-35 Revised Gross Income line chart

![](img/bfb362756a85d7209eea121a5a434438_271_0.png)

The Select Data Source dialog box is also useful when you want to add more data series to a chart. For example, if Haywood wanted to include other financial estimates in an existing chart, he could add the data series to the existing chart rather than creating a new chart. To add a data series to a chart, select the chart, click the Select Data button in the Data group on the Chart Tools Design tab to open the Select Data Source dialog box, click the Add button, and then select range for the data series.

## Exploring Other Chart Types

Excel provides many chart types tailored to specific needs in finance, statistics, science, and project management. One chart that is often used in finance and statistics is the histogram.

## Creating a Histogram

A histogram is a column chart displaying the distribution of values from a single data series. For example, a professor might create a histogram to display the distribution of scores from a midterm exam. There is no category series for a histogram; instead, the data values are automatically grouped into ascending categories, or bins, with the histogram displaying the number of data points falling within the bin. So a histogram of midterm exam scores might consist of four bins corresponding to exam scores of 60 to 70, 70 to 80, 80 to 90, and 90 to 100. The number and placement of the bins is arbitrary and is chosen to best indicate the shape of the distribution.

You will use a histogram chart to summarize data from the market survey. Part of the survey included demographic information such as the respondent’s gender and annual income. Haywood wants a histogram displaying the income distribution for Backspace Gear’s most likely customers, which will help him better market Backspace Gear to its core customer base.

To create a histogram of income distribution:

- 1. Go to the Market Data worksheet.
- 2. In the Market Data worksheet, click the Name box, type the range E6:E506, and then press the Enter key to select the data values containing the annual income of the 500 survey respondents.
- 3. On the ribbon, click the Insert tab.
- 4. In the Charts group, click the Insert Statistic Chart button to display a list of statistic charts supported by Excel.
- 5. Click the Histogram subtype (the first subtype in the Histogram section). The histogram of the income data appears in the Market Data worksheet.
- 6. With the chart selected, click the Cut button in the Clipboard group on the Home tab (or press the Ctrl+X keys).
- 7. Go to the Market Summary worksheet, click cell F4, and then click the Paste button (or press the Ctrl+V keys) to paste the histogram chart at the top of the worksheet.
- 8. Resize the chart so that it covers the range F4:M14.
- 9. Change the chart title to Annual Income, and then change the color of the chart title to bold Green, Accent 6, Darker 25%; Calibri Light font.
- 10. Change the fill color of the chart area to the same Green, Accent 6, Lighter 60% theme color used with other charts, and then change the plot area fill color to the White, Background 1 theme color. See Figure 4-36.

### Figure 4-36 Histogram of annual income

![](img/bfb362756a85d7209eea121a5a434438_272_0.png)

The histogram shows that most of the respondents are clustered around incomes of $59,000 to $100,000 per year. The lowest incomes are in the $20,000 to $30,000 range with some very few respondents having incomes around $175,000. Excel created the histogram with 17 bins. The number of bins is used to cover the range of values from the smallest income value up to the largest. This can result in odd-sized ranges. Haywood suggests that you change the width of each bin to 20,000. You can modify the bins by editing the values in the horizontal axis of the histogram chart.

> **TIP**
> To combine bin values, set the Overflow bin and Underflow bin values in Axis Options section.

## To modify the bins used in the histogram:

- 1. Double-click the horizontal axis values to select them and open the Format Axis pane.
- 2. Click the Axis Options button near the top of the Format pane, and then click Axis Options to expand the list. Excel displays a list of options to set the size and number of bins used in the histogram.
- 3. Click the Bin width button option, change the width of the bins from the default value of 9700 to 20000, and then press the Tab key. See Figure 4-37.

### Figure 4-37 Histogram with new bin widths

![](img/bfb362756a85d7209eea121a5a434438_273_0.png)

By changing the bin widths, you made the histogram easier to read and interpret. The distribution of the income values shows that there are a couple of outlying incomes in the 160,000 to 180,000 range, but almost all of the annual incomes are reported in the 60,000 to 100,000 range.

## Creating a Pareto Chart

Another important statistical chart is the Pareto chart, which is used to indicate which factors are the largest contributors to an outcome value. Pareto charts are often used in quality control studies to isolate the most significant factors in the failure of a manufacturer process. They can also be used with market research to indicate which factor and combination of factors is the most crucial business decision. Pareto charts appear as combination charts, combining a column chart and a line chart. The column chart lists the individual values sorted from the most significant factor to the least significant. The line chart provides the cumulative percentage that each factor contributes to the whole.

Haywood's market survey asked respondents to list which one of the following factors was most important in choosing their pack: brand name, customer support, price, and quality. He wants you to display this information in a Pareto chart that shows the factor that was listed most often in the survey results followed by the factor that was listed second-most often in the survey results, and so forth.
