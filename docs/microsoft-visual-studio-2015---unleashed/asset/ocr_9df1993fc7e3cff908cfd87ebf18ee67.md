The Extract Interface dialog box also shows the generated name and the new filename for the interface. The generated name is simply the fully qualified name of the interface. This is used by the class for implementation of the interface. The New File Name text box shows the filename for the interface. All extracted interfaces result in the creation of a new file. The tool tries to keep the filename in sync with the interface name.

The last thing to do is select which members of the object you want to publish as an interface. Of course, only public members are displayed in this list. For this example, select the members Delete, Id, Name, and Save.

Clicking the OK button generates the interface. The only change that is made to the Invoice class is that it now implements the new interface, as in the following line of code.

Click here to view code image

```
public class Invoice : IBusinessEntity
```

The interface is then extracted to a new file. Listing 9.4 shows the newly extracted interface.

# LISTING 9.4 The Extracted Interface

Click here to view code image

```
namespace Contoso.Fx.Common
{
    interface IBusinessEntity
    {
        int Id { get; set; }
        string Name { get; set; }
        void Delete();
        void Save();
    }
}
```

The next step in the example is to go out to each domain object and implement the new interface. This is not exactly refactoring, but Visual Studio does help make this easier. Once you indicate that the given object implements an interface, Visual Studio pops up the light bulb in the code editor. This helps implement the interface. Figure 9.21 shows the light bulb that results from typing IBusinessEntity after the Order class declaration.