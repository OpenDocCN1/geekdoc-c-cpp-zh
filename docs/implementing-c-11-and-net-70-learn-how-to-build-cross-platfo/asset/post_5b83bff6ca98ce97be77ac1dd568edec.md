
## Blazor WebAssembly overview

This concludes the basic overview of features that are applicable to both Blazor WebAssembly and Blazor Server. Now, we will have a look at the process of setting up a Blazor WebAssembly project.

We can create a new Blazor WebAssembly project either from the corresponding template in the IDE or by running the following command, which will create a project with the name of BlazorWasmDemo:

```
dotnet new blazorwasm -o BlazorWasmDemo
```

WASM is a commonly used abbreviation for WebAssembly. So, this is why we used it in the preceding command.

Once the project is created, let us have a look at its structure. The first thing that we will look at is the topmost layout, which is provided by the `index.html` file inside the `wwwroot` folder. This plain HTML file provides the structure to the Blazor WebAssembly application; it is used as an outer shell by all Blazor Components. This is where HTML headers are defined, along with any placeholder elements, additional scripts, and style references.

A noteworthy script reference is a reference to the `_framework/blazor.webassembly.js` file. This file provides all JavaScript that is needed for rendering client-side Razor Components and providing interop functionality between them and plain JavaScript. Therefore, if you need to add any JavaScript that is meant to work alongside Blazor, you will need to add this code (or a reference to a JS file) after this script file reference.

Next, we have `_Imports.razor` file in the root of the project folder. This file is needed for listing any namespaces that we want to make available for import into Razor Components.

Then, there is `App.razor` file, which acts as the root element of the Blazor application itself. This is the file which determines what layout file is used and what to display if the path specified in the browser does not match with any Razor Component. Additionally, this is the file where you would not add custom logic for other error responses, such as the user not being authorized. This file is registered inside `Program.cs` file and is inserted into an appropriate HTML element on the following line:

```
builder.RootComponents.Add<App>("#app");
```

By default, this will be an element where the id attribute is set to the app inside the index.html file.

By default, the `App.razor` file points at the `MainLayout` as the layout component. This layout can be found in the `MainLayout.razor` file inside the `Shared` folder. This will be the default layout Razor components will use unless it is overwritten with the @layout directive. The layout has some top-level HTML and Razor elements. The content of the Razor component that we navigate to will replace the @Body directive in the layout.

Then, we have the individual Razor components. These are placed inside the Pages folder and have a Razor extension. Other than that, the entrypoint into the compiled part of a Blazor WebAssembly app is Program.cs, just like in most .NET application types.

This concludes the overview of the basic Blazor WebAssembly project structure. So far, we have covered scenarios where both the markup and the code are placed in the same file. But when you have a complex markup and complex code, this arrangement does not necessarily ensure the best readability. So, Blazor allows you to split the markup and the code into separate files. This is known as code-behind approach. This is what we will have a look at next.

## Using code-behind approach

If you want to move the C# code from the Razor file into a separate file, you will need to create the file with the same name as your Razor file but give it an additional CS extension. To demonstrate this, we will split the content of the FetchData.razor file into two separate files. To do so, we will create FetchData.razor.cs file alongside our original FetchData.razor file and will populate it with the following content:

```
using Microsoft.AspNetCore.Components;
using System.Net.Http.Json;

namespace BlazorWasmDemo.Pages;

public class FetchDataBase : ComponentBase
{
    [Inject] HttpClient Http { get; set; }

    protected WeatherForecast[]? forecasts;

    protected override async Task OnInitializedAsync()
    {
        forecasts =
        await Http.GetFromJsonAsync<WeatherForecast[]>
        ("sample-data/weather.json");
    }
}

public class WeatherForecast
{
    public DateOnly Date { get; set; }

    public int TemperatureC { get; set; }

    public string? Summary { get; set; }

    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

We are inheriting from ComponentBase class because every Razor component must inherit from ComponentBase. Please note that we have also called our class FetchDataBase, which is different from our original FetchData component. This is because Blazor would still treat these two files as two separate classes. The implementation of code-behind functionality is performed via inheritance. This is also why we have changed the access modifier on all members from private to protected.

Please note the field with the [Inject] attribute. This attribute is used for injecting services into code-behind files of Razor components instead of using the constructor injection. This attribute is equivalent to using @Inject in Razor components.

In this class, we are loading some data from the weather.json file that can be found in the sample-data folder when the component is initiated. The content of the file is as follows:

```
[
    {
        "date": "2022-01-06",
        "temperatureC": 1,
        "summary": "Freezing"
    },
    {
        "date": "2022-01-07",
        "temperatureC": 14,
        "summary": "Bracing"
    },
    {
        "date": "2022-01-08",
        "temperatureC": -13,
        "summary": "Freezing"
    },
    {
        "date": "2022-01-09",
        "temperatureC": -16,
        "summary": "Balmy"
    },
    {
        "date": "2022-01-10",
        "temperatureC": -2,
        "summary": "Chilly"
    }
]
```

Now, we will replace the content of the FetchData.razor file with the following:

```
@page "/fetchdata"
@inherits FetchDataBase

<PageTitle>Weather forecast</PageTitle>

<h1>Weather forecast</h1>

<p>This component demonstrates fetching data from the server.</p>

@if (forecasts == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Date</th>
                <th>Temp. (C)</th>
                <th>Temp. (F)</th>
                <th>Summary</th>
            </tr>
        </thead>
        <tbody>
@foreach (var forecast in forecasts)
{
    <tr>
        <td>@forecast.Date.ToShortDateString()</td>
        <td>@forecast.TemperatureC</td>
        <td>@forecast.TemperatureF</td>
        <td>@forecast.Summary</td>
    </tr>
}
        </tbody>
    </table>
}
```

As we can see, the entire @code section has been removed. And the file now inherits from the FetchDataBase class. Otherwise, it is functionally identical to what it was before.

Another interesting feature of Blazor is its ability to interoperate with JavaScript on your Web page, which we will have a look at next.

## JavaScript Interop

JavaScript interop functionality in Blazor allows both the C# code to call JavaScript methods and the JavaScript code to call C# methods. Let us demonstrate how it works. First, we will add the following script element to the index.html file from the wwwroot folder anywhere below the reference to the Blazor JavaScript library:

```
<script>
window.displayAlert = () => {
    alert('Counter successfully increased');
}
</script>
```

Please note that the **displayAlert** method is added to the scope of the window. This is the scope Blazor works with. Otherwise, the method would be unreachable to Blazor code.

Then, we will open the **Counter.razor** file in the **Pages** folder and will replace its content with the following:

```
@page "/counter"
@inject IJSRuntime JS

<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    private async Task IncrementCount()
    {
        currentCount++;

        await JS.InvokeVoidAsync("displayAlert");
    }
}
```

To make the JavaScript interop work, we have injected an **IJSRuntime** object, which is registered automatically alongside all other Blazor dependencies. This service allows us to call any suitable JavaScript method. In our case, we are calling the **displayAlert** method via **InvokeVoidAsync** because it does not return any value. However, if we wanted to extract a value from a JavaScript method, we would use **InvokeAsync** instead. Also, if the JavaScript method accepts any parameters, we would pass them after the method name. For example, if we had a method called **getFullName** that accepted two string parameters and returned a string, we would call it in the following manner:
