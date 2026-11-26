RootFiles: This element contains one or more RootFile elements. Each RootFile element has one attribute: Location. This attribute indicates where the file will be copied to on the server, relative to the SharePoint root folder on the file system. For example, to deploy a configuration file to the ~/14/CONFIG directory on the server, the Location attribute value would be set to CONFIG\MyConfigFile.config. Note that your file must exist in the same location relative to the root of the solution as well as the ~/14/ directory. That means that, to deploy a configuration file to the ~/14/CONFIG directory on the web server, the solution must also contain a folder called CONFIG in the root of the solution, and the custom configuration file must be placed in that folder.

The following snippet is an example of a RootFiles element telling SharePoint to deploy a file called MyConfigFile.config to the ~/14/CONFIG folder on the web server.

![](bbox=[0.05, 0.31, 0.1, 0.38])

```
<RootFiles>
    <RootFile Location="CONFIG\\MyConfigFile.config" />
</RootFiles>
```

TemplateFiles: This element contains one or more TemplateFile elements. Each TemplateFile element functions just like a RootFile element, except that template files get deployed relative to the ~/14/TEMPLATE folder instead of the ~/14/ directory. As with root files, a template file must exist in the same location within the solutions as the location to which the file will be deployed on the server.

The following snippet is an example of a TemplateFiles element telling SharePoint to deploy a file called MyUserControl.aspx to the ~/14/TEMPLATE/CONTROLTEMPLATES folder on the web server.

![](bbox=[0.05, 0.59, 0.1, 0.66])

```
<TemplateFile
    Locations="CONTROLTEMPLATES\\MyUserControl.ascx" />
</TemplateFiles>
```

SiteDefinitionManifests: This element contains one or more SiteDefinitionManifest elements and is used for deploying site definitions to the server. The SiteDefinitionManifest element has the same Location attribute as the RootFile and TemplateFile elements. This Location value points to the location of the custom site definition to be deployed, relative to the root of the solution. When the solution is deployed, it will copy the folder into the ~/14/TEMPLATE/SiteTemplates directory on the server.

For a site definition to be available for use, it must have an XML configuration file, and this file must be deployed to a culture-specific directory in the ~/14/TEMPLATE directory on the server. The culture-specific folder must be named according to the culture's locale identification number. For example, the American English version of a site definition configuration file would need to be deployed to the ~/14/TEMPLATE/1033/XML directory.