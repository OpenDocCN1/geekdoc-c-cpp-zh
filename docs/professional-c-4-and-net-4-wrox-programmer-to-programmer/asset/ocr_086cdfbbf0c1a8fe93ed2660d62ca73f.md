+   3. The properties to be displayed can be selected. The `SelectionMode` of the list box is set to `MultiSimple`.
+   4. The filter to limit the search can be entered. The default value set in this dialog box searches for all user objects: `(objectClass=user)`.
+   5. Now the search can start.

# Get the Schema Naming Context

This application has only two handler methods: one method for the button to load the properties and one to start the search in the domain. First, you read the properties of the user class dynamically from the schema to display it in the user interface.

In the handler `buttonLoadProperties_Click()` method, `SetLogonInformation()` reads the username, password, and host name from the dialog box and stores them in members of the class. Next, the method `SetNamingContext()` sets the LDAP name of the schema and the LDAP name of the default context. This schema LDAP name is used in the call to set the properties in the list box: `SetUserProperties()`.

```
```csharp
private void OnloadProperties(object sender, RoutedEventArgs e)
{
    try
    {
        SetLogonInformation();
        SetNamingContext();
        SetUserProperties(schemaNamingContext);
    }
    catch (Exception ex)
    {
        MessageBox.Show(String.Format("check your input! {0}", ex.Message));
    }
}
```
```

`code snippet UserSearch/MainWindow.xaml.cs`

In the helper method `SetNamingContext()`, you are using the root of the directory tree to get the properties of the server. You are interested in the value of only two properties: `schemaNamingContext` and `defaultNamingContext`.

```
```csharp
private void SetNamingContext()
{
    using (var de = new DirectoryEntry())
    {
        string path = "LDAP://" + hostName + "rootDSE";
        de.UserName = username;
        de.Password = password;
        de.AuthenticationType = AuthenticationTypes.Secure;
        schemaNamingContext = de.Properties["schemaNamingContext"][0].ToString();
        defaultNamingContext = de.Properties["defaultNamingContext"][0].ToString();
    }
}
```
```

# Get the Property Names of the User Class

You have the LDAP name to access the schema. You can use this to access the directory and read the properties. You are interested in not only the properties of the user class but also those of the base