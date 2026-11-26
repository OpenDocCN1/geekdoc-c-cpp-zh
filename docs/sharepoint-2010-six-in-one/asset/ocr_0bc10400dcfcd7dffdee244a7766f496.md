Content types do not have internal and display names the way columns do. Notice that you can assign a group name to your content type, so that your content type will appear under that group name on the Content Type administration page, just as you would add a group name to your column.

It's fairly easy to create a new content type element in Visual Studio. First, create a new Visual Studio project and point that project to your development SharePoint site. Add a new item to your project, using the SharePoint 2010 Content Type project item template. When you do so, SharePoint will contact the development site and will show you all the content types that are installed in that particular site collection. Choose the content type that you want your new custom content type to inherit from, and SharePoint will automatically generate the content type CAML for you. Keep in mind that if you want to add columns to the content type that are not already installed in the site collection, you must be sure to add the custom columns to your solution (as described in the previous section) and then reference them in your new content type.

# List, List Template, and List Instance Elements

A list schema defines the structure of a kind of list. One or more definitions can be created from that schema, and one or more instances of a list can be generated from that definition. For example, if you want to create a new document library in your site, you might select the Documents list template. However, you might create two instances using that template: one called Company Documents and another called Departmental Documents. They both use the same definition, but they are two different libraries.

Figure 8-7 demonstrates the one-to-many relationship between list schemas, definitions, and instances.

![](bbox=[0.105, 0.602, 0.655, 0.882])

FIGURE 8-7