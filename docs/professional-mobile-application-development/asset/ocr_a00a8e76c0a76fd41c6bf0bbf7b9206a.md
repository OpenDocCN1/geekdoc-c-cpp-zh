![](bbox=[0.095, 0.105, 0.755, 0.465])

FIGURE 8-8: Expression Blend for Visual Studio

# WINDOWS PHONE 7 PROJECT

Ultimately, a Windows Phone 7 project is similar to a Silverlight project, which is technically a subset of WPF. This section goes over the ins and outs of the Windows Phone 7 project structure, and gives you some resources for adding to the stock controls in the SDK.

# Silverlight vs. Windows Phone 7

Silverlight contains a subset of APIs from the .NET Framework, all optimized to run in a browser host so that it can be run cross-platform. The Windows Phone 7 SDK is a subset of that. When porting third-party Silverlight libraries you have to make sure they build against the WP7 version of Silverlight because some of the APIs don't transfer.

Windows Phone 7 contains a fair amount of controls for your application, but they are not all inclusive. Multiple control toolkits have been released on CodePlex; see http://silverlight.codeplex.com/ (Microsoft) and http://coding4fun.codeplex.com/ (independent developer).

Most of the companies that produce control packages for WPF and Silverlight have created Windows Phone 7 control packages as well. Telerik (http://www.telerik.com/products/windows-phone.aspx), ComponentOne (http://www.componentone.com/SuperProducts/StudioWindowsPhone/), and Infragistics (http://www.infragistics.com/dotnet/netadvantage/windows-phone.aspx#Overview) all have prebuilt and skinnable control packs for Windows Phone 7 ranging in price from roughly $100 to $1,500.