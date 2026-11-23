```
<div id="weatherIcon">
    <img src=".. /.. /Content/<%= 
    SkyTypeRenderer.ToImageFileName(forecastModel.Skies) %>.gif" alt="<%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %> Graphic" />
</div>
<div id="weatherText">
    <%= SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
<td>
<td>
<td>
<div id="weatherIntroText">We are forecasting that the weather in <%= 
forecastModel.Location %> will be:</div>
<div id="averageTemperatureDisplay">
    <%= forecastModel.AverageTemperature %> degrees with <%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
<div>
    Consider wearing <%= AttireRenderer.ToAttireString(forecastModel.ToAttire()) %>
</div>
<tr>
</tr>
<%= Html.ActionLink("Back to Index","Index","Forecast") %>
</asp:Content>
```

Code snippet Views/Forecast/For.aspx

Again, this is being done in C#, but doing so using the minimum code of executable code, the title part of the page, it starts off with a user friendly title so that when the end user has multiple browser windows open, they will know which one is the Forecast page. ViewData.Model carries an object that represents the thing that the page should bind to. In this case, to make this work a strongly typed reference to the model is useful:

```
<% var forecastModel = (Forecast) ViewData.Model; %>
```

This allows the following snippet that sets the title text to be written:

```
Forecast for <%= forecastModel.Location %>
```

The body of the page is a little more work. Note that each page content area, delimited by <asp:Content> tags, has an independent scope, so it is necessary to put in a strongly typed declaration for forecastModel again:

```
<% var forecastModel = (Forecast) ViewData.Model; %>
```

The first bit of code that is encountered is for the icon used to display the weather. The view helper has a routine to provide the name of a file. The page is going to leverage that to provide the html that will be used to show the image:

```
<div id="weatherIcon">
    <img src=".. /.. /Content/<%= 
    SkyTypeRenderer.ToImageFileName(forecastModel.Skies) %>.gif" alt="<%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %> Graphic" />
</div>
```