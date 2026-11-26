It's possible to instruct SharePoint where to place the configuration file by using an element called WebTempFile, which is a child element of the SiteDefinitionManifest element, and contains a Location attribute specifying the relative location of the file within the solution.

Creating a custom site definition is beyond the scope of the current chapter.

> For a complete list of Locale IDs, visit http://msdn.microsoft.com/en-us/goglobal/bb964664.aspx.

+   DWPFiles: Web Part configuration files are deployed using the DWPFiles element. The DWPFiles element can contain one or more DWPFile elements, corresponding to each Web Part configuration file. (These configuration files have either a .dwp or a .webpart extension.) DWP files are deployed to a directory called wpcatalog, which sits inside the IIS web application folder on the file system. The DWPFiles element has an attribute called FileName, which is used to pass on the name of the configuration file. Using the FileName attribute drops the file right in the root of the wpcatalog directory. The element now has an additional element called Location, which you can use to pass a path to the file. The path is relative to the wpcatalog directory.

The following code snippet would place the Web Part file in a directory called MyVisualWebPart inside the wpcatalog directory.

```
<DwpFiles>
    <DwpFile Location="MyVisualWebPart\MyVisualWebPart.webpart" />
</DwpFiles>
```

code snippet Manifest.xml

+   ApplicationResourceFiles: Resource files are XML that contain localized translations of text that appears in SharePoint and are deployed using the ApplicationResourceFiles element, which can in turn have one or more ApplicationResourceFile child elements. The location attribute specifies the location of the resource file relative to the solution root. This file will be copied to the ~/14/TEMPLATE/Resources directory on the server.

+   CodeAccessSecurity: The CodeAccessSecurity element is used for passing in a custom Code Access Security (CAS) policy. Creating custom CAS policies is an advanced topic that is outside the scope of the current chapter.

# FEATURES AND SOLUTIONS IN VISUAL STUDIO 2010

In previous versions of SharePoint, one of the great barriers to developing custom SharePoint solutions was the lack of available development tools. The user community released development tools for SharePoint that plugged into Visual Studio 2008 and eventually Microsoft released the Visual Studio Extensions for Windows SharePoint Services (VSeWSS). VSeWSS provided several