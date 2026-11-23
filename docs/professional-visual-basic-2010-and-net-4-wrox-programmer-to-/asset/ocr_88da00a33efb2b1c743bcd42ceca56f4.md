# Building a Feature

With the site and site collection in place, you can move on to building a Feature. At the core of a Feature are XML documents that define the Feature and its elements. In fact, simple Features can be created with the XML documents alone.

You'll create just such a Feature, one that does the following: creates a list of contacts and populates it with some data, provisions a page that displays the contacts in the list, and adds a link to the page to the containing site. Using Windows Explorer, create a folder named SimpleFeature. This folder will contain the files that define the Feature, along with the page that displays the list of contacts. The first document you'll create is known as the Feature manifest. Using any text or XML editor you like, create a new file named feature.xml and save it into the SimpleFeature folder created earlier. Add the following Collaborative Application Markup Language to the file:

```
<Feature
    xmlns="http://schemas.microsoft.com/sharepoint/*"
    Id="BEAR3CD0-EFIF-4341-87C4-6B83C59D2162"
    Title="Simple Feature"
    Description="No Visual Studio here"
    Scope="Web"
    Hidden="FALSE">
    <ElementManifests:
    <ElementManifest Location="elements.xml" />
    <ElementFile Location="Contacts.aspx" />
    </ElementManifests>
</Feature>
```

Code snippet from feature.xml

# COLLABORATIVE APPLICATION MARKUP LANGUAGE (CAML)

Collaborative Application Markup Language is XML that conforms to specific schemas defined by SharePoint. It is used in configuration files and code to define features and elements, to query data contained in lists, to define how data is rendered to the browser, and much more. We'll explore several uses of CAML in this chapter. More information is available in this article from the SharePoint Foundation SDK: http://msdn.microsoft.com/en-us/library/ms426449(office.14).aspx

When copying a sample like the one above, it is considered a best practice to replace any GUIDs you find. In this case, replace the ID attribute of the Feature with a freshly generated GUID. This eliminates the chance that you will have multiple Features with the same unique identifier in your farm. You can generate a GUID using the guidgen.exe command-line utility from the Windows SDK (see Figure 24-3). You can also access this utility from Visual Studio by selecting Tools ➤ Create GUID from the main menu.

Several aspects of the Feature are defined by the attributes of the Feature XML element. The Title and Description are the text displayed on the page where the Feature will be activated or deactivated, and the Scope determines the level at which the Feature will be activated.

![](bbox=[0.63, 0.67, 0.93, 0.915])

FIGURE 24-3