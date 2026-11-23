
}
catch (Exception ex)
{
    MessageBox.Show(String.Format("check your input! {0}", ex.Message));
}
}

### code snippet UserSearch/MainWindow.xaml.cs

In FillResult(), you do a normal search in the complete Active Directory Domain as you saw earlier. SearchScope is set to Subtree, the Filter to the string you get from a TextBox object, and the properties that should be loaded into the cache are set by the values the user selected in the list box. The PropertiesToLoad property of the DirectorySearcher is of type StringCollection where the properties that should be loaded can be added using the AddRange() method that requires a string array. The properties that should be loaded are read from the ListBox listBoxProperties with the property SelectedItems. After setting the properties of the DirectorySearcher object, the properties are searched by calling the SearchAll() method. The result of the search inside the SearchResultCollection is used to generate summary information that is written to the text box textResult.Text:

```
private void FillResult()
{
    using (var root = new DirectoryEntry())
    {
        root.Username = username;
        root.Password = password;
        root.Path = String.Format("LDAP://{0}/({1})*",
            hostname, defaultNamingContext);
        using (var searcher = new DirectorySearcher())
        {
            searcher.SearchRoot = root;
            searcher.SearchScope = SearchScope.Subtree;
            searcher.Filter = textFilter.Text;
            searcher.PropertiesToLoad.AddRange(
                listBoxProperties.SelectedItems.Cast<string>().ToArray());
            SearchResultCollection results = searcher.FindAll();
            var summary = new StringBuilder();
            foreach (SearchResult result in results)
            {
                foreach (string propName in result.Properties.PropertyNames)
                {
                    foreach (object p in result.Properties[propName])
                    {
                        summary.AppendFormat("{0}: {1}", propName, p);
                        summary.AppendLine();
                    }
                }
                summary.AppendLine();
            }
            textResult.Text = summary.ToString();
        }
    }
}
```

Starting the application gives you a list of all objects where the filter is valid (see Figure 52-11).

![](img/70ec1e507fa16a933b9a183760a019c9_1686_0.png)

### FIGURE 52-11

## ACCOUNT MANAGEMENT

Previous to .NET 3.5, it was difficult to create and modify user and group accounts. One way to do that was by using the classes from the System.DirectoryServices namespace, or by using the strongly typed native COM interfaces. New since .NET 3.5 is the assembly System.DirectoryServices.AccountManagement that offers a abstraction to the System.DirectoryServices classes by offering specific methods and properties to search, modify, create, and update users and groups.

The classes and their functionality are explained in the following table.

| CLASS | DESCRIPTION |
|---|---|
| PrincipalContext | With the PrincipalContext, you configure the context of the account management. Here, you can define if an Active Directory Domain, the accounts from the local system, or an application directory should be used. You set this by setting the ContextType enumeration to one of the values: Domain, Machine, or ApplicationDirectory. Depending on the context type, you can also define the name of the domain and specify a username and password that are used for access. |
| Principal | Principal is the base class of all principals. With the static method FindByIdentity(), you can get a Principal identity object. With this object, you have access to properties such as name, description, distinguished name, and the object type from the schema. If you need more control over the principal than is available by the properties and methods of this class, you can use the method GetUnderlyingType(), which returns the underlying DirectoryEntry object. |
| AuthenticablePrincipal | AuthenticablePrincipal derives from Principal and is the base class for all principals that can be authenticated. There are several static methods to find principals, such as by logon or lockout times, by incorrect password attempts, or by password set time. Using instance methods, you can change the password and unlock an account. |
| UserPrincipal, ComputerPrincipal | UserPrincipal and ComputerPrincipal derive from the base class AuthenticablePrincipal and, thus, have all properties and methods the base class has. UserPrincipal is the object that maps to a user account and ComputerPrincipal maps to a computer account. With UserPrincipal, you can get many properties to get set information about the user, for example, EmailAddress, GivenName, and VoiceTelephoneNumber. |
| GroupPrincipal | Groups cannot authenticate; that's why GroupPrincipal derives directly from the principal class. With GroupPrincipal, you can get members of the group with the Members property and the GetMembers() method. |
| PrincipalCollection | The PrincipalCollection contains a group of Principal objects; for example, the Members property from the GroupPrincipal class returns a PrincipalCollection object. |
| PrincipalSearcher | PrincipalSearcher is an abstraction of the DirectorySearcher class with special use for account management. With PrincipalSearcher, there's no need to know about the LDAP query syntax because this is created automatically. |
| PrincipalSearchResult<T> | Search methods from the PrincipalSearcher and Principal classes return a PrincipalSearchResult<T>. |

The following sections look at some scenarios in which you can use the classes from the System.DirectoryServices.AccountManagement namespace.

## Display User Information

The static property Current of the UserPrincipal class returns a UserPrincipal object with information about the currently logged-on user:

```
using (var user = UserPrincipal.Current)
{
    Console.WriteLine("Context Server: {0}", user.Context.ConnectedServer);
    Console.WriteLine(user.Description);
    Console.WriteLine(user.DisplayName);
    Console.WriteLine(user.EmailAddress);
    Console.WriteLine(user.GivenName);
    Console.WriteLine("{0:D}", user.LastLogon);
}
```

### code snippet AccountManagementSamples/Program.cs

Running the application displays information about the user:

```
Context Server: Magellan.cninnovation.local
Developer, Author, Trainer, Consultant
Christian Nagel
Christian@ChristianNagel.com
Christian
2009/09/25
```

## Create a User

You can use the UserPrincipal class to create a new user. First a PrincipalContext is required to define where the user should be created. With the PrincipalContext, you set the ContextType to an enumeration value of Domain, Machine, or ApplicationDirectory, depending on whether the directory service, the local accounts of the machine, or an application directory should be used. If the current user does not have access to add accounts to Active Directory, you can also set a user and password with the PrincipalContext that is used to access the server.

Next, you can create an instance of UserPrincipal passing the principal context, and setting all required properties. Here, the GivenName and EmailAddress properties are set. Finally, you must invoke the Save() method of the UserPrincipal to write the new user to the store:

```
using (var context = new PrincipalContext(ContextType.Domain, "cninnovation"))
using (var user = new UserPrincipal(context, "Tom", "P@ssW0rd", true))
{
    user.GivenName = "Tom";
    user.EmailAddress = "Test@test.com";
}
user.Save();
```

### code snippet AccountManagementSamples/Program.cs

## Reset a Password

To reset a password from an existing user, you can use the SetPassword() method from a UserPrincipal object:

```
using (var context = new PrincipalContext(ContextType.Domain, "cninnovation"))
using (var user = UserPrincipal.FindByIdentity(context, IdentityType.Name,
    "Tom"))
{
    user.SetPassword("Pa$sW0rd");
    user.Save();
}
```

### code snippet AccountManagementSamples/Program.cs

The user running this code needs to have the privilege to reset a password. To change the password from an old one to a new one, you can use the method ChangePassword().

## Create a Group

A new group can be created in a similar way to creating a new user. Here, just the class GroupPrincipal is used instead of the class UserPrincipal. As in creating a new user, the properties are set, and the Save() method is invoked:

```
using (var ctx = new PrincipalContext(ContextType.Domain, "cninnovation"))
using (var group = new GroupPrincipal(ctx))
{
    group.Description = "Sample group";
    group.DisplayName = "Wrox Authors";
    group.Name = "Moderators";
}
group.Save();
```

### code snippet AccountManagementSamples/Program.cs
