You don't want users of FitnessTrackerPlus to go through all of that hassle so you should provide the confirm password field. A quick look at the users table shows that the `confirm_password` field does not exist anywhere. You could add the field to the database, but again, you don't want to store any information that is really necessary. The `confirm_password` field is really only used once for client-side validation of the new password. LINQ to SQL generated the `UserInformation` class as a partial class, so extending it to include this new property should not be a problem. You do, however, have one problem with this approach. In Silverlight 2, when creating a "WCFSilverlight Enabled" web service, you can easily create another partial class in a separate UserInformation.cs file. From there, you could add the `confirm_password` property and decorate it with the `DataMember` annotation. This is all that is needed to get WCF to serialize the new property to the Silverlight client. Of course, if you required change notification, you would need to implement the `PropertyChanged` event for the new property. In this implementation, the resulting code might look like the following:

```
```csharp
public partial class UserInformation
{
    private string confirm_password_value;

    [DataMember]
    public string confirm_password
    {
        get { return confirm_password_value; }
        set
        {
            confirm_password_value = value;
            if (PropertyChanged != null)
                PropertyChanged(this, new
                PropertyChangedEventArgs("confirm_password"));
        }
    }
}
```
```

Seems easy enough, right? Well, you aren't using a WCF service in FitnessTrackerPlus. You are using the WCF RIA Services framework, which unfortunately, does not work quite the same way. If you need to add a property that should be serialized to the Silverlight client but is not part of the original database schema you have a couple of choices. The first possibility is to utilize the new shared code feature of the WCF RIA Services framework. In this scenario, you would add a new `UserInformation` partial class to your ASP.NET project and call the file `UserInformation.shared.cs`. In here, you could add the `confirm_password` property. Any classes, methods, or properties that exist in a shared.cs file will be copied as is into the generated client-side code. Here is what `UserInformation.shared.cs` would look like,

```
```csharp
using System.ComponentModel.DataAnnotations;
using System.Web.Ria.Data;
using FitnessTrackerPlus.Web.Data;

namespace FitnessTrackerPlus.Web.Data
{
    public partial class UserInformation
    {
        public string confirm_password { get; set; }
    }
}
```
```