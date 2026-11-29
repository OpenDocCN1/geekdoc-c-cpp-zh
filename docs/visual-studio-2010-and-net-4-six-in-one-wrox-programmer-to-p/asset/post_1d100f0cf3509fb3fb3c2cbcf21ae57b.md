
- View — This layer displays the application’s UI.
- Controller — This layer controls user interaction, works with the Model, and selects the appropriate View to render and display the UI.

The first MVC version in ASP.NET was released as an add-on framework for ASP.NET 3.5 SP1. The second release of ASP.NET MVC is shipped with Visual Studio 2010. It focuses on better developer productivity, and providing the infrastructure for handling large, enterprise web developer projects.

MVC 2 is included in ASP.NET 4 Beta 2 and includes the following new features and capabilities:

- Areas — With the help of areas, controllers and views can be grouped to building subsets of a large application. You can implement each area as a separate ASP.NET MVC project so that the complexity of the application can be easier to maintain.

- Data Annotation Attribute validation support — This lets you add validation logic to a model by adding metadata attributes to a class property. This provides a metadata-driven validation of user inputs.

- Templated helpers — These help you associate display and edit templates with data types. With the help of them, you can reduce the amount of typing of HTML code.

- Dynamic data — Dynamic data simplifies the creation of data-driven web applications by discovering the LINQ-to-SQL or Entity Framework data model, and determining the appropriate rendering method of the UI.

Following are the main benefits of the MVC architecture:

- It’s capable of building strongly layered applications so that business functions can be separated from data accessing and displaying.

- Web applications with MVC architecture are easy to maintain.

- Creating unit tests for the application is easy.

One more important benefit of ASP.NET 4.0 is that particularly liked by many professional developers is the capability in ASP.NET 4.0 to create pages optimized for search engines. Search Engine Optimization (SEO) is the process of site and page optimization for search engines that results in higher relevance and ranking.

ASP.NET 4.0 provides some new capabilities designed to improve your sites and pages for SEO. The most relevant new capabilities are the support of manipulating the metadata headers and search engine friendly routing.

## SUMMARY

As you have seen in this chapter, ASP.NET has experienced a huge amount of improvement over the last eight years. It has evolved from a basic web development language to a very powerful, modern, and impressive environment.

In Chapter 16, you’ll learn more about charting controls in ASP.NET.

## ASP.NET Charting Controls

For a long time, no Chart controls were shipped with Visual Studio. If you wanted to use them, you had to buy one from a user interface (UI) component vendor, or download Open Source charting components with the appropriate license. With Visual Studio 2010 and .NET Framework 4.0, Microsoft ships two Chart controls — one for Windows Forms applications, and another one for ASP.NET applications. In Chapter 14, you learned about the features of the Windows Forms Chart control.

Although ASP.NET and Windows Forms are very different in their UI principles, the two Chart controls share the same concepts. After you have learned one of them, you can start using the other one in a few minutes.

With Visual Studio 2010, you can drag a Chart control directly from the Toolbox to your design surface. You can easily set up both Chart controls through the dozens of properties they exploit. Charts can have great design-time support. When you change a property, the design-time view changes accordingly.

You can choose from more than 30 chart types and customize them through general and chart type-specific properties. The Chart control supports data binding and many manipulations, including filtering, sorting values, and applying financial formulas.

Most concepts of the Windows Forms Chart control treated in Chapter 14 are the same for the ASP.NET Chart control, including the chart elements and their structure, most property and method names, chart types, three-dimensional chart handling, customization, data manipulations, and many more. If you have skipped Chapter 15, you can still understand how to use the ASP.NET Chart control. However, you won't have the overview of charting concepts that you would after reading that chapter.

In this chapter, you will learn about the specific features and behaviors for the ASP.NET Chart control:

- Creating charts — You will learn about the basic steps of creating ASP.NET charts, handling postback events, and binding your data to a chart.
- Rendering ASP.NET charts — Although when using Windows Forms charts, you do not have to deal with their rendering, because of the distributed nature of web applications, with ASP.NET charts, you have several rendering options. You will learn about them in this chapter.
- Chart state management — State management is a fundamental concept for all web applications. In this chapter, you will learn how the ASP.NET Chart control implements this concept.
- User interactivity — A chart itself is “only” a static figure conveying to you a thousand words. Adding interactivity to a chart improves the user experience your customers can have when facing their data. In this chapter, you’ll discover how you can use the ASP.NET Chart control to provide interactivity for the user.

> In this chapter, you will build and analyze simple ASP.NET Web Application projects. Most code samples in this chapter can be found in the PetShopCharts sample ASP.NET application. You can download the source code files from the book’s download site at www.wrox.com. The focus is on the ASP.NET Chart control and not on ASP.NET development in general. You do not need to set up Internet Information Services (IIS) on your computer. All samples work with the ASP.NET Development Server installed with Visual Studio 2010. You’ll be able to build these samples even if you’re a novice web developer.

### CREATING CHARTS

Chapter 14 examined many details surrounding the creation and use of Windows Forms Chart controls, and discussed how to use them to create simple applications. Although the ASP.NET Chart control shares the same concepts as the Windows Forms control, you must follow different guidelines when creating charts in web applications — because of the distributed nature of the web. In this section, you create a few samples to learn how to start using charts in ASP.NET.

### Adding a Chart Control to a Page

Create a new ASP.NET Empty Web Application and name it SimpleAspNetChart. Add a new Web Form item with the name Default.aspx. It becomes the default startup page of the application. Use the Source view of Default.aspx page by clicking the Source tab at the bottom of the document window — unless you are not already in this view. On the Toolbox, expand the Data tab, drag a Chart control, and drop it between the <div> and </div> HTML tags. The chart automatically creates Series and ChartArea elements, as you can see in Listing 16-1.

### LISTING 16-1: Default.aspx after Adding the Chart Control

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind=
    "Default.aspx.cs" Inherits="SimpleAspNetChart.Default" %>
<%@ Register assembly="System.Web.DataVisualization, Version=4.0.0.0,
    Culture=neutral, PublicKeyToken=31bf3856ad364e35"
    namespace="System.Web.UI.DataVisualization.Charting"
    tagprefix="asp" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
    <asp:Chart ID="Chart1" runat="server">
    <Series>
    <asp:Series Name="Series1">
    </asp:Series>
    </Series>
    <ChartAreas>
    <asp:ChartArea Name="ChartArea1">
    </asp:ChartArea>
    </ChartAreas>
    </asp:Chart>
    </div>
    </form>
</body>
</html>
```

As the <%@ Register %> directive shows, the Chart control can be found in the System.Web.DataVisualization assembly.

When you turn to Design view, you can see the chart displays sample data. But when you run the application, only an empty chart is displayed. You can add data points to the chart in the Design view by editing the Points property of Series1 in the Series Collection Editor or manually typing data points in the Source view.

```
<asp:Chart ID="Chart1" runat="server" Width="490px">
<Series>
<asp:Series Name="Series1"/>
```
