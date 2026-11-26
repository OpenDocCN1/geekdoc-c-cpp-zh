# Chapter 11

In Chapter 11 you will see some possible techniques that you can use in order to generate revenue for the FitnessTrackerPlus application. Whether you deploy FitnessTrackerPlus to a shared hosting provider or you decide to have your own dedicated servers set up to host the site there will most certainly be a cost associated with it. Of course, generating revenue and making a profit off of the site is never usually a bad thing either. In this chapter I will show you how to integrate Pay-Per-Click advertisements directly into the Silverlight application. In case you decide that you don't want to subject your users to any kind of advertisements but still want to generate some money to offset your hosting costs, I will also show you how to charge recurring monthly fees for access to the site by using the Subscriptions feature of the PayPal developer API.

# Chapter 12

In Chapter 12 I will cover how to perform the final build steps for the application as well as show you step by step how to deploy the site to a live shared hosting provider in Discount ASP.NET. You will see how Discount ASP.NET provides several unique tools that make deployment of a Silverlight-based site simple and painless. Some of these tools include utilities to manage IIS, SQL Server and more.

# Getting Started

Before you move on to the next chapter on application architecture, I wanted to get you started with the project. Silverlight 4 development can be done with the full version of Visual Studio or the freely available Express edition that can be downloaded at http://www.microsoft.com/Express. For this book I will be using Visual Studio 2010 Professional Edition as well as the free SQL Server 2008 Express edition with Advanced Services. When downloading the free edition of SQL Server Express, choose the Advanced Services option which includes the SQL Server Management Studio tool, which you will be using throughout this book to make modifications to the application database.

Once you have your development environment set up, you will need to download several installation packages that are required for Silverlight development. All of the required packages are available for download at http://silverlight.net. This web site is considered the main source of Silverlight programming information for developers, and contains very useful starter tutorials as well as webcasts and online forums. Once on the site, you will see the following downloads:

+   - Silverlight 4 Tools for Visual Studio 2010
+   - Microsoft Expression Blend 3 Trial
+   - Silverlight Toolkit
+   - WCF RIA Services

Downloading the Expression Blend Trial is considered optional and I will be providing raw XAML for any user interface code that is presented in the book. Visual Studio 2010 now includes complete designer support for XAML pages, and the Expression tools provide designers with some advanced tools geared specifically towards website designers. As a developer, I find that the improved tooling in Visual Studio 2010 is more than sufficient for developing XAML pages, and will not cover the Blend tool in this book.