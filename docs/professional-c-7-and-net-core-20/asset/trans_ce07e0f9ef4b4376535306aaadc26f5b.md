

```
request2.ThinkTime = 1;
request2.Headers.Add(new WebTestRequestHeader("Referer",
    "http://localhost:44336/"));
yield return request2;
request2 = null;
//...
}
```

And this is the request to send an HTTP POST request to the Register page that is passing form data:

```
WebTestRequest request6 =
    new WebTestRequest("http://localhost:44336/Account/Register");
request6.Method = "POST";
request6.ExpectedResponseUrl = "http://localhost:44336/";
request6.Headers.Add(new WebTestRequestHeader("Referer",
    "http://localhost:44336/Account/Register"));
FormPostHttpBody body = new FormPostHttpBody();
request6.Body.FormPostParameters.Add("Email", "sampletest.com");
request6.Body.FormPostParameters.Add("Password", "Pass$word");
request6.Body.FormPostParameters.Add("ConfirmPassword", "Pass$word");
request6.Body.FormPostParameters.Add("__RequestVerificationToken",
    this.Context["__RequestVerificationToken"].ToString());
request6.Body = body;
yield return request6;
request6 = null;
```

With some data you enter in forms, it can be a good idea to add flexibility by taking the data from a data source. Using the Web Test Editor, you can add a database, CSV file, or XML file as a data source (see Figure 28-13). With this dialog box, you can change form parameters to take data from a data source.

![](img/f39ef1cbdb002552be11a83e02969baf_960_0.png)

## 图 28-13

Adding a data source modifies the testing code. With a data source, the test class is annotated with the DeploymentItem attribute (if a CSV or XML file is used), and with dataSource and DataBinding attributes:

```
[DeploymentItem("webloadtestproject\\EmailTests.csv",
    "webloadtestproject")]
[DataSource("Microsoft.VisualStudio.TestTools.DataSource.CSV",
    "|DataDirectory|\\webloadtestproject\\EmailTests.csv",
    Microsoft.VisualStudio.TestTools.DataAccessMethod.Sequential,
    Microsoft.VisualStudio.TestTools.WebTesting.DataBindingSelectColumns
    ("EmailDataSource.EmailTests.csv", "EmailDataSource.EmailTests.csv",
    "EmailDataSource.EmailTests.csv", "sampleTest.com",
    "EmailDataSource.EmailTests.csv", "sampleTest.com")]
public class NavigateAndRegister : WebTest
{
    // ...
}
```

Now, in the code the data source can be accessed using the Context property of the WebTest that returns a WebTestContext to access the required data source via an index:

```
request.Body.FormParameters.Add("Mail",
    this.Context["EmailDataSource.EmailTests.csv.sampleTest.com"].ToString()));
```

## 运行 Web 测试

With the tests in place, the testing can start. You can run—and debug—the test directly from the Web Test Editor. Remember to start the web application before you start the test. When you run the test from the Web Test Editor, you can see the resulting web pages as well as the detail information about requests and responses as shown in Figure 28-14.

![](img/f39ef1cbdb002552be11a83e02969baf_961_0.png)

## 图 28-14

Using Web Load Tests, you can simulate a high load on the web application. Clicking on the solution item Local.testsettings, you can select to run the tests on Visual Studio Team Services for running the tests on multiple servers (see Figure 28-15). For the sample, we'll stay on the local machine.

![](img/f39ef1cbdb002552be11a83e02969baf_962_0.png)

## 图 28-15

In the Web Test dialog, you can influence the test runs by specifying a browser type, simulating think times, and running the test multiple times (see Figure 28-16).

> 注意。使用 Visual Studio 对 Web 应用进行负载测试需要 Visual Studio 企业版。如果您没有企业版，可以查看替代方案：Selenium—http://www.seleniumhq.org/。

![](img/f39ef1cbdb002552be11a83e02969baf_963_0.png)

## 图 28-16

## 摘要

In this chapter, you've seen the most important aspects about testing applications: creating unit tests, coded UI tests, and Web tests.

Visual Studio offers a Test Explorer to run unit tests, no matter whether they have been created using MSTest or xUnit. This chapter also showed you triple A in action: Arrange, Act, and Assert.

With coded UI tests, you've seen how to create recordings and adapt the recordings to modify the UI testing code as needed.

With ASP.NET Core Web applications, you've seen how the TestHost class can be used for integration tests, and this chapter gave you an introduction to the web load and performance tests from Visual Studio.

Although testing helps with fixing issues with applications before they are deployed, Chapter 29, “Tracing, Logging, and Analytics,” helps you fix applications that are running.

## 跟踪、日志记录和分析

## 本章内容

- Simple tracing with EventSource
- Advanced tracing with EventSource
- Creating a custom trace listener
- Using the ILogger interface
- Using Visual Studio App Center with Windows apps

## 本章 Wrox.com 代码下载

The Wrox.com code downloads for this chapter are found at www.wrox.com on the Download Code tab. The source code is also available at https://github.com/ProfessionalCSharp/ProfessionalCSharp7 in the directory Diagnostics.

The code for this chapter is divided into the following major examples:

- SimpleEventSourceSample
- EventSourceSampleInheritance
- EventSourceSampleAnnotations
- ClientApp/MyApplicationEvents
- LoggingSample
- WinAppAnalytics

## 诊断概述

As release cycles for applications become faster and faster, it's becoming more and more important to learn how the application behaves while it's running in production. What exceptions are occurring? Knowing what features are used is also of interest. Do users find the new feature of the app? How long do they stay in the page? To answer these questions, you need real-time information on the application.

When you're getting information about the application, you need to differ logging, tracing, and analytics. With logging, error information is recorded in centralized places. This information is used by system administrators to find out issues with applications. Tracing helps to find out which method is called by which method. This information is useful for development, and you should turn it off when the application runs in production. With .NET, the same technology can be used for logging and tracing using classes from the System.Diagnostics namespace. Analytics gives information about the users, where they reside, what operating system version they use, and what features they use in the application. This helps to know if there are some issues with the application based on a location, hardware, or an operating system, and it also helps to understand what the users are doing. Users might not find a new feature of the application if it’s hard to find out about this feature.

This chapter explains how to get real-time information about your running application to identify any issues that it might have during production or to monitor resource usage to ensure that higher user loads can be accommodated. This is where the namespace System.Diagnostics.Tracing comes into play. This namespace offers classes for tracing using Event Tracing for Windows (ETW).

One way to deal with errors in your application, of course, is by throwing exceptions. However, an application might not fail with an exception, but it still doesn’t behave as expected. The application might be running well on most systems but have a problem on a few. On the live system, you can change the log by starting a trace collector and get detailed live information about what’s going on in the application. You can do this using ETW.

If there are problems with applications, the system administrator needs to be informed. The Event Viewer is a commonly used tool that not only the system administrator should be aware of but also the software developer. With the Event Viewer, you can both interactively monitor problems with applications and can add subscriptions to be informed about specific events that happen. ETW enables you to write information about the application.

Application Insights is a Microsoft Azure cloud service that enables you to monitor apps in the cloud. With just a few lines of code, you can get detailed information about how a web application or service is used. Visual Studio App Center allows monitoring of Windows and Xamarin apps. After you’ve registered the app, you just need a few lines of code to receive useful information about the app.

This chapter explains how you can use them for your applications.

## 使用 EventSource 进行跟踪

Tracing enables you to see informational messages about the running application. To get information about a running application, you can start the application in the debugger. During debugging, you can walk through the application step by step and set breakpoints at specific lines and when you reach specific conditions. The problem with debugging is that a program with release code can behave differently from a program with debug code. For example, while the program is stopping at a breakpoint, other threads of the application are suspended as well. Also, with a release build, the compiler-generated output is optimized and, thus, different effects can occur. With optimized release code, garbage collection is much more aggressive than with debug code. The order of calls within a method can be changed, and some methods can be removed completely and be called in place. There is a need to have runtime information from the release build of a program as well. Trace messages are written after both debug and release code.

A scenario showing how tracing helps is described here. After an application is deployed, it runs on one system without problems, whereas on another system intermittent problems occur. When you enable verbose tracing, the system with the problems gives you detailed information about what’s happening inside the application. The system that is running without problems has tracing configured just for error messages redirected to the Windows event log system. Critical errors are seen by the system administrator. The overhead of tracing is very small because you configure a trace level only when needed.

