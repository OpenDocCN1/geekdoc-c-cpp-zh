```
}
set
{
    resourceCulture = value;
}

// <summary>
// Looks up a localized string similar to Chapter.
// </summary>
internal static string Chapter
{
    get
    {
        return ResourceManager.GetString("Chapter*", resourceCulture);
    }
}

// ...

internal static System.Drawing.Bitmap WroxLogo
{
    get
    {
        object obj = ResourceManager.GetObject("WroxLogo", resourceCulture);
        return ((System.Drawing.Bitmap)(obj));
    }
}
}
```

# The System.Resources Namespace

Before moving on to the next example, this section concludes with a review of the classes contained in the System.Resources namespace that deal with resources:

+   > **ResourceManager**—Can be used to get resources for the current culture from assemblies or resource files. Using the ResourceManager, you can also get a ResourceSet for a particular culture.
+   > **ResourceSet**—Represents the resources for a particular culture. When a ResourceSet instance is created, it enumerates over a class, implementing the interface IResourceReader, and it stores all resources in a Hashtable.
+   > **IResourceReader**—This interface is used from the ResourceSet to enumerate resources. The class ResourceReader implements this interface.
+   > **ResourceWriter**—This class is used to create a resource file. ResourceWriter implements the interface IResourceWriter.
+   > **ResXResourceSet, ResXResourceReader, and ResXResourceWriter**—These are similar to ResourceSet, ResourceReader, and ResourceWriter, but they are used to create an XML-based resource file, .resx, instead of a binary file. You can use ResXFileRef to make a link to a resource instead of embedding it inside an XML file.
+   > **System.Resources.Tools**—This namespace contains the class StronglyTypedResourceBuilder to create a class from a resource.

# WINDOWS FORMS LOCALIZATION USING VISUAL STUDIO

In this section, you create a simple Windows Forms application that demonstrates how to use Visual Studio 2012 for localization. This application does not use complex Windows Forms or have any real inner functionality because the key feature it is intended to demonstrate here is localization. In the automatically