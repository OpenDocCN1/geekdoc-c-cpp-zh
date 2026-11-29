# LISTING 16-15 (continued)

```
// --- Set up Ajax event handling
Chart_Click += new ImageMapEventHandler(Chart1_Click);
foreach (Series series in this.Chart1.Series)
{
    series.PostBackValue = "Series:" + series.Name + ", #INDEX";
}
Chart1.Attributes["onclick"] =
    ClientScript.GetPostBackEventReference(this.Chart1, "*").
    Replace("('*", "Chart: '_getPostBackEventReference('");
Chart1.Style[HtmlTextWriterStyle.Position] = "relative";
ClientScript.RegisterClientScriptBlock(
    typeof(Chart),
    "*",
    @"function _getCoord(event) {if(typeof(event.x)==='undefined')" +
    "return event.layerX+", "+event.layerY;}" +
    "return event.x+","+event.y;}",
    true);
}
protected void Chart1_Click(object sender, ImageMapEventArgs e)
{
    Chart1.Titles["MessageTitle"].Text = "Nothing";
    string[] input = e.PostBackValue.Split(':');
    if (input.Length == 2)
    {
        string[] seriesData = input[1].Split(',');
        if (input[0].Equals("Series"))
        {
            Chart1.Titles["MessageTitle"].Text = "Last Clicked Element: " +
                seriesData[0] + " - Data Point #" + seriesData[1];
        }
        else if (input[0].Equals("Chart"))
        {
            var hit = this.Chart1.HitTest(
                Int32.Parse(seriesData[0]),
                Int32.Parse(seriesData[1]));;
            if (hit != null)
            {
                Chart1.Titles["MessageTitle"].Text =
                    "Last Clicked Element: " + hit.ChartElementType.ToString();
            }
        }
    }
}
}
```