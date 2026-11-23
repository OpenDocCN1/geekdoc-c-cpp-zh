
Regardless of whether the partial-case or multi-case approach is used, the net result is a relatively easy, scalable way to parse XML documents and extract the data into strongly typed domain objects for further processing.

```
let results = extract XmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

And because the results of the extraction are a sequence of strongly typed objects, we could use pattern-matching again to walk through the sequence and do something more meaningful with the objects contained therein:

![](img/1a8325e3442402ea66a50047eacf6e46_331_0.png)

```
let results = extract XmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
    match r with
    | ? Ship as s ->
        Console.WriteLine("The ship {0} {1}",
            s.Name,
            if s.Jump = true
            then "is jump-capable"
            else "is slower-than-light")
    | ? Person as p ->
        Console.WriteLine("Found {0}", p.Name)
    | _ ->
        ()
```

Code snippet XMLActivePatternDemo.fs

Regardless of what work needs to be done, the active patterns feature of F# allows for some easily read and easily maintained code.

## SUMMARY

In this chapter, we have covered how you deal with XML using F# employing two of the most common methods that F# programmers will use, LINQ-to-XML and XML DOM. LINQ-to-XML approaches that eschew XPath can certainly work; however, XPath, especially if others you are working with understand XPath, tends to produce more concise queries. Which you use is a matter of choice that is made most commonly by the group you are working with, any organizational standards you might have, or lacking any of those constraints, personal preference.

## ASP.NET MVC

### WHAT'S IN THIS CHAPTER?

- Building websites
- Integrating C# views with F# controllers and models
- Keeping concerns properly separated
- Understanding the MVC pattern applied to F#

While F# is a strong contender in many areas of the development stack, it has not been traditionally thought of as a great candidate for development of code on the UI layer. This is especially true for platforms like WinForms, which promote a sense of statefulness that flows through not just the UI, but through the object model that a UI might be bound to. Most UI technologies of the WinForm era (including ASP.NET WebForms) are tied to the idea of mutating control objects as a core mechanism by which you promote interaction between a presentation object (MVP pattern) or ViewModel (MVVM pattern), and mutable UI objects (like controls with a .Text property). For such a stateful model, F# is merely an average OO language on the .NET framework, with no real compelling application besides being yet another language option.

For other models, however, that depend less on state maintenance — such as MVC frameworks — F# is far more compelling. In this chapter, you learn how to use F# with the ASP.NET MVC framework. We demonstrate an example of writing an ASP.NET MVC application that demonstrates how to use F# to simplify web development.

### OVERVIEW

It is not that controversial to say that ASP.NET WebForms was designed in a manner to make web development “safe” for programmers from the world of Windows development, with events tied to controls where processing happens on the server. Unfortunately, this attempt at abstraction is a great example of what Joel Spolsky calls a "leaky abstraction" (http://www.joelonsoftware.com/Articles/LeakyAbstractions.html). That is, despite how hard we try to hide that development is being done over the Web, the latency between, say, a user's click on the client side, and the response handled on the server side, means that most developers end up worrying about concerns related to the detail that the framework tries to abstract away.

Put another way, we don't have to do much coding in ASP.NET WebForms before Requests, Responses, and plumbing that makes web programming actually work rear their heads. There is little you can do in ASP.NET WebForms without having to realize that the application is on the Web. The abstraction of a window with click events breaks down very quickly!

ASP.NET MVC grew from a premise that developers are better off admitting that web apps are best thought of as the HTML-based services they actually are, rather than as an abstraction of a programming model designed for a very different set of assumptions. It does not hurt that the framework is designed with testability in mind. However, this moving from a stateful model to a service-based model has other important ramifications to the F# programmer.

As is covered in Chapter 23, F# is a great language for service development. ASP.NET MVC is merely a more complex type of service that, rather than serving up JSON or XML, serves up HTML based on a HTTP request. In this chapter, we demonstrate writing a completely stateless application using F# and the ASP.NET MVC Framework.

### FORECAST'R — THE WORLD'S SIMPLEST WEATHER FORECAST SITE

To demonstrate this, this chapter builds on the weather example started with Chapter 20 to build out a website that implements the following user story:

> As a human, to quickly determine whether I should wear a light jacket, a parka, a raincoat, a bikini, or in the case of a forecasted Zombie takeover, body armor. I want to know what weather to expect.

To build this out, the following steps apply:

- Build out a domain that models a weather forecast.
- Create a repository that can populate the domain.
- Build a controller that provides a means for an outside service to access the domain.
- Add an ASP.NET MVC website that leverages the controller and makes the system usable by humans.

To get started, I encourage you to become familiar with the project setup steps described by Tomas Petricek on his blog: http://tomasp.net/blog/fsharp-mvc-web.aspx. This setup explains how to set up an F#/C# hybrid project that uses C# for views but F# for everything else.

### Modeling the Domain

If we are going to have a weather forecasting site, it will probably need to have a model that covers different types of possible weather. Such a model might start as follows:

```
namespace FSharpBook.Models
type SkyType =
    | Sunny
    | Overcast
    | PartlyCloudy
    | Snow
    | Rain
    | Hurricane
    | Zombies
```

Code snippet ForecastModel.fs

SkyType is a discriminated union that represents different types of weather that are possible. Others may be added, but this is a good initial list that allows a developer to know whether a parka is needed. Others could be added (that is, PartlySunny, Showers, and so on), but the current set should be enough for a really simple site.

Of course, it is not enough just to give an indication of temperature, knowing just because it is sunny, it does not mean that a coat isn't needed. Without a temperature, it could be sunny, but a bone chilling -30 degrees outside. It would also be useful to know the location of our forecast, in case the user entered Paris, but got Paris, Texas instead of Paris, France. The following is added to the same file, ForecastModel.fs:

```
type Forecast = { Location:string; AverageTemperature:double; Skies:SkyType }
```

To implement a simple forecast model as asked for in the user story, a simple record type with a Location, AverageTemperature, and Skies — will determine whether it will be wet and how cold or hot it will be.

Of course, something is needed that will provide a means to get a forecast. For that, a repository should be created from which forecast information can be obtained.

It isn't just what the model does, but it is also what the model does not do. It is not doing any work to retrieve actual forecast data from outside sources — that is a concern for the repository. Nor does it care about how anything is rendered — that is a concern for the view — not the model. The only things that belong in the model are considerations about how it is going to internally represent weather, and any behavior that might be added. For example, behavior can be added to Forecast that allows it to return something that specifies what kind of attire should be worn. Assume the following choices to attire the user might be interested in wearing:

```
type Attire =
    | Bikini
    | Normal
    | LightJacket
```

![](img/1a8325e3442402ea66a50047eacf6e46_334_0.png)

![](img/1a8325e3442402ea66a50047eacf6e46_334_1.png)
