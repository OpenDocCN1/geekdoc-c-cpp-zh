```
</View>
</Views>
<Forms>
  <Form Type="DisplayForm" Url="DispForm.aspx">
    <SetupPath>pages\form.aspx</SetupPath>
    <WebPartZoneID="Main" />
  </Form>
  <Form Type="EditForm" Url="EditForm.aspx">
    <SetupPath>pages\form.aspx</SetupPath>
    <WebPartZoneID="Main" />
  </Form>
  <Form Type="NewForm" Url="NewForm.aspx">
    <SetupPath>pages\form.aspx</SetupPath>
    <WebPartZoneID="Main" />
  </Form>
</Forms>
<MetaData>
</MetaData>
</List>
```

Each list definition must also have an element manifest containing a ListTemplate element that tells SharePoint where to find the list definition file. The ListTemplate element gives the list definition an ID (which will be used when instantiating instances of the list), and gives SharePoint additional information about properties of the list definition. Listing 8-9 shows a sample ListTemplate element.

![](bbox=[0.05, 0.42, 0.1, 0.48])

# LISTING 8-9: ListTemplate.xml

```
<Elements xmlns="http://schemas.microsoft.com/sharepoint/*">
  <ListTemplate
    Name="PublicationsListDefinition*"
    Type="10000"
    BaseType="1"
    OnQuickLaunch="TRUE"
    SecurityBits="11"
    Sequence="110"
    DisplayName="Publications"
    Description="My List Definition"
    Image="/_layouts/images/itdl.png"
    DocumentTemplate="121"/>
</Elements>
```

Some of the properties assigned to the ListTemplate element might have already been defined in the Schema.xml file, but the ListTemplate element overrides those values. The idea is that you could create more than one list definition based on the same schema. For instance, you could have a list definition called Publications defined in a Schema.xml file. You could create one ListTemplate element that has versioning enabled and another that doesn't. When users try to create a new list, they would see one list template called Publications with Versioning and another called Publications without Versioning. Both of these list templates reference the same underlying schema and include the same columns, content types, views, and so on, but they are configured slightly differently. To sum up, the List element provides a base list definition, and the ListTemplate element tells SharePoint which definitions should appear in the browser when a user tries to create a new list or library (as shown in Figure 8-8).