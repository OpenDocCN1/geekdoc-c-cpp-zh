# LISTING 16-19: AjaxRealTimeSample.aspx.cs

```
```csharp
using System;

namespace PetShopCharts
{
public partial class AjaxRealTimeSample : System.Web.UI.Page
{
const int NewPoints = 10,
const int MaxPoints = 100,
const int LowerBound = 10,
const int UpperBound = 100,
const int StepBack = 20,
const int SingleStep = 5;

protected void Page_Load(object sender, EventArgs e)
{
if (!IsPostBack)
{
var rand = new Random((int)DateTime.Now.Millisecond);
foreach (var series in Chart1.Series)
{
series.Points.AddXY(0, rand.Next(LowerBound, UpperBound));
}
Timer1_Tick(this, EventArgs.Empty);
}
}

protected void Timer1_Tick(object sender, EventArgs e)
{
var rand = new Random((int)DateTime.Now.Ticks);
foreach (var series in Chart1.Series)
{
var lastYValue = series.Points[series.Points.Count - 1].YValues[0];
var lastXValue = series.Points[series.Points.Count - 1].XValue + 1;
for (int index = 0; index < NewPoints; index++)
{
lastValue += rand.Next(1 - SingleStep, SingleStep);
if (lastValue >= UpperBound)
lastValue = StepBack;
else if (lastValue <= LowerBound)
lastValue += StepBack;
series.Points.AddXY(lastXValue++, lastValue);
}
}
}
// --- Remove points from the left chart side if number of
// points exceeds the maximum number.
while (this.Chart1.Series[0].Points.Count > MaxPoints)
{
foreach (var series in this.Chart1.Series)
```
```