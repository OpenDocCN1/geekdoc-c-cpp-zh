![](bbox=[0.065, 0.105, 0.525, 0.455])

# FIGURE 8-8

List definitions can be incredibly difficult to define manually. Luckily, you rarely have to. To create a custom list definition in Visual Studio, you can use one of two SharePoint 2010 project item templates. The List Definition project item template will ask you which kind of list you would like to create (such as document library or announcement list), then will generate a list definition schema for you, which you can modify as necessary. If you would like your list to be preconfigured to contain a particular content type and that content type's columns, you can select the List Definition from Content Type project item template. This template will show you all the content types that are currently installed on your development SharePoint site, and will ask you to select a content type to base your list definition on.

To generate an instance of a list, you will use the ListInstance element. This element tells SharePoint which list template to use, as well as information such as the display name, description, and URL of the new list. Listing 8-10 shows a sample ListInstance element.

```
LISTING 8-10: ListInstance.xml

<ListInstance Title="Publications"
              OnQuickLaunch="TRUE"
              TemplateType="10000"
              Url="Lists/Publications"
              Description="List of publications">
</ListInstance>
```