```
return null;
} }
```

For accessing the class BookDataTemplateSelector from XAML code, the class is defined within the Window resources:

```
<arc:BookDataTemplateSelector x:Key="bookTemplateSelector" />
```

Now the selector class can be assigned to the ItemTemplateSelector property of the ListBox:

```
<ListBox DockPanel.Dock="Left" ItemsSource="{Binding}" Margin="5"
 MinWidth="120" IsSynchronizedWithCurrentItem="True"
 ItemTemplateSelector="{StaticResource bookTemplateSelector}"/>
```

When running the application, you can see different data templates based on the publisher, as shown in Figure 36-9.

![](bbox=[0.152, 0.392, 0.702, 0.672])

# Binding to XML

WPF data binding has special support for binding to XML data. You can use XmlDataProvider as a data source and bind the elements by using XPath expressions. For a hierarchical display, you can use the TreeView control and create the view for the items by using the HierarchicalDataTemplate.

The following XML file containing Book elements is used as a source in the next examples:

```
<?xml version="1.0" encoding="utf-8" ?>
<Books>
 <Book isbn="978-0-470-12472-7">
  <Title>Professional C# 2008</Title>
  <Publisher>Wrox Press /Publisher>
  <Authors>
   <Author>Christian Nagel</Author>
   <Author>Bill Evjen</Author>
   <Author>Jay Glynn</Author>
   <Author>Karli Watson</Author>
  </Authors>
 </Book>
```