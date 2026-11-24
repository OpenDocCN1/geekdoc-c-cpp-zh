# The FormView Control

FormView can be considered the templated version of the DetailsView. It renders one record at a time, picked from the associated data source and, optionally, provides paging buttons to navigate between records. Unlike the DetailsView control, FormView doesn't use any internal generation of markup and requires the programmer to define the rendering of each item by using templates. The FormView can support any basic operation its data source provides.

Note that the FormView requires you to define everything through templates, not just the things you want to change. The FormView has no built-in rendering engine and is limited to printing out the user-defined templates.

In ASP.NET 4, the FormView control offers a new property—the RenderOuterTable Boolean property—through which you can skip the usual <table> tag surrounding the generated markup. This opens up easier CSS styling opportunities, but it also comes at the cost of losing autformatting capabilities.

# The GridView Control

The GridView is the successor to the DataGrid control and provides its same set of basic capabilities, plus a long list of extensions and improvements. As mentioned, the DataGrid—which is still fully supported in ASP.NET—is an extremely powerful and versatile control. However, it has one big drawback: it requires you to write a lot of custom code, even to handle relatively simple and common operations such as paging, sorting, editing, or deleting data. The GridView control was designed to work around this limitation and make two-way data binding happen with as little code as possible. The control is tightly coupled to the family of new data source controls, and it can handle direct data source updates as long as the underlying data source object supports these capabilities.

This virtually codeless two-way data binding is by far the most notable feature of the new GridView control, but other enhancements are numerous. The GridView control is an improvement over the DataGrid control also because it has the ability to define multiple primary key fields, new column types, and style and templating options. The GridView also has an extended eventing model that allows you to handle or cancel events such as inserting, deleting, updating, paging, and more.

# The ListView Control

The ListView control is fully template-based and allows you to control all aspects of the user interface via templates and properties. ListView operates in a way that closely resembles the behavior of existing data-bound controls, such as FormView or DataList. However, unlike these controls, the ListView control never creates any user-interface layout on its own. Every markup tag that the control emits is entirely under the developer's control, including header, footer, body, item, selected item, and so on.