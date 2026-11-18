Since AOT compilation creates a self-contained executable that no longer relies on any external .NET dependencies, you cannot run it in Debug mode. Therefore, to compile your project into an executable, you will need to publish it in Release mode. This can be done by executing the following command from the project folder:

```
dotnet publish -c Release
```

Next, we will briefly cover an alternative Blazor WebAssembly project template that you can use.

# Empty Blazor WebAssembly template

If you use the default Blazor WebAssembly project template, it will give you all the dependencies and examples that you need. But then you will have to remove all the default Razor Components because they have been intended purely for demonstration purposes and do not provide any useful functionality.

But, if you are already familiar with Blazor, you can just initiate an empty Blazor project that does not have any of these demo components. The template is called blazorwasm-empty and can be applied to a new project by executing the following command:

```
dotnet new blazorwasm-empty -o EmptyBlazorWasm
```

Once created, the project will have fewer files than the original Blazor WebAssembly project. The difference is demonstrated in figure 7.1:

![](bbox=[0.23, 0.55, 0.7, 0.76])

Figure 7.1: The difference between the default Blazor WebAssembly project and an empty project

So far, we have covered Blazor WebAssembly as a stand-alone, self-contained application. But we can also host it inside an ASP.NET Core application and make it load automatically as one of its views.