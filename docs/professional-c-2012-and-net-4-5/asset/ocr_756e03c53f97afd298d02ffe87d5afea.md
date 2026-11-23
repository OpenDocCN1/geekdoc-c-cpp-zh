implementing IResourceReader; this requirement is fulfilled by DatabaseResourceReader (code file DatabaseResourceReader\DatabaseResourceResourceSet.cs):

```
public class DatabaseResourceSet : ResourceSet
{
    internal DatabaseResourceSet(string connectionString, CultureInfo culture)
        : base(new DatabaseResourceReader(connectionString, culture))
    {
    }

    public override Type GetDefaultReader()
    {
        return typeof(DatabaseResourceReader);
    }
}
```

# Creating a DatabaseResourceManager

The third class you have to create is the custom resource manager. DatabaseResourceManager is derived from the class ResourceManager, and you only have to implement a new constructor and override the method InternalGetResourceSet.

In the constructor, create a new Dictionary<string, DatabaseResourceSet> to store all queried resource sets and set it in the field ResourceSets defined by the base class (code file DatabaseResourceReader\DatabaseResourceManager.cs):

```
public class DatabaseResourceManager : ResourceManager
{
    private string connectionString;
    private Dictionary<string, DatabaseResourceSet> resourceSets;

    public DatabaseResourceManager(string connectionString)
    {
        this.connectionString = connectionString;
        resourceSets = new Dictionary<string, DatabaseResourceSet>();
    }
}
```

The methods of the ResourceManager class that you can use to access resources (such as GetString and GetObject) invoke the method InternalGetResourceSet to access a resource set where the appropriate values can be returned.

In the implementation of InternalGetResourceSet, you first check whether the resource set for the culture queried for a resource is already in the hash table; if so, you return it to the caller. If the resource set is not available, you create a new DatabaseResourceSet object with the queried culture, add it to the dictionary, and return it to the caller:

```
protected override ResourceSet InternalGetResourceSet(
    CultureInfo culture, bool createIfNotExists, bool tryParents)
{
    DatabaseResourceSet rs = null;

    if (resourceSets.ContainsKey(culture.Name))
    {
        rs = resourceSets[culture.Name];
    }
    else
    {
        rs = new DatabaseResourceSet(connectionString, culture);
        resourceSets.Add(culture.Name, rs);
    }
```