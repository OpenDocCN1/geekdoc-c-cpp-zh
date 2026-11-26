SharePoint 2010 introduces a new optional attribute to the Solution element: ResetWebServerModeOnUpgrade. This attribute tells SharePoint what it should do when the solution itself is being upgraded on the server. The possible values are Recycle (which tells SharePoint to simply recycle the IIS worker process) or StartStop (which tells SharePoint to reboot the IIS server).

Another optional attribute, called SharePointProductVersion, is for informational purposes only. It simply contains the version of SharePoint that the solution is targeted for, whether that value is 12.0 (for Windows SharePoint Services 3.0) or 14.0 (for SharePoint Foundation 2010).

Finally, the Solution element can have an additional attribute called DeploymentServerType. In general, this value will be set to WebFrontEnd to indicate that the files will be deployed to a front-end web server. Alternatively, the solution could be deployed to a SharePoint application server, in which case the attribute value would be ApplicationServer. If this attribute is not used, SharePoint will use a default value of WebFrontEnd.

# SAFE CONTROLS

One of the benefits of SharePoint's framework is its usability; users can easily upload files, including ASPX files. Because ASPX files can contain code that could conceivably execute within the SharePoint environment, this presents a security risk. To reduce that risk, it's necessary to explicitly tell SharePoint which controls on a page have permission to execute (preventing end users from adding malicious or unhelpful code to an ASPX page they add to a site). You do this by marking a control as "safe" in the SharePoint web application's web.config file. Because presumably only farm administrators would have permission to access the IIS server's file system to get access to the web.config file to make the change, this prevents end users from embedding and executing unauthorized code on pages they add to a SharePoint site. In practice, what this means is that, if you want to deploy an assembly containing one or more Web Part classes, you must mark the Web Part assembly and types as safe.

The following code snippet demonstrates a sample Solution element:

```
<Solution SolutionId="6ef0f225-21f4-40a3-9871-91e71be08a24" ResetWebServer="TRUE" DeploymentServerType="WebFrontEnd" />
```

The Solution element can contain a number of child elements, listed in the following sections. (Note that these are presented in a long bulleted list, interspersed with code snippets and other material.)