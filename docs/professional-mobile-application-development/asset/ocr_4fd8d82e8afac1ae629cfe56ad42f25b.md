Prior to Windows Phone SDK version 7.1, a manual process using the svcutil command-line tool was required to create the service entities. As of 7.1, to reference an OData feed you need only to right-click your project, choose Add Service Reference, enter in the URL of your service (as shown in Figure 8-16), and click Go. After it has found the service it should enumerate the models. You are then allowed to update the namespace and create this reference.

![](bbox=[0.52, 0.1, 0.93, 0.37])

FIGURE 8-16: Service reference for OData

Once you create the service you can start working with the Panorama control to bind the data available from these entities.

After you have made this service, be sure to reference this entity context when your page needs to make calls to the service:

```
readOnly DerbyNamesEntities context = new DerbyNamesEntities(new Uri('http://localhost:1132/DerbyNames.svc/'));
```

# Derby Names

To bind data to your Panorama item you need to set the ItemsSource and TextBlock bindings.

Each individual entry in the DerbyNames entity in OData (Figure 8-16) contains properties for Name and League, which you will bind to the TextBlocks in your Panorama item.

# ODATA

```
<entry>
<id>http://localhost:1132/DerbyNames.svc/DerbyNames(29530)</id>
<title type="text"></title>
<updated>2012-04-17T01:11:56Z</updated>
<author>
<name />
</author>
<link rel="edit" title="DerbyName" href="DerbyNames(29530)" />
<category
term="DerbyNamesModel.DerbyName" scheme=
"http://schemas.microsoft.com/ado/2007/08/dataservices/scheme"
/>
<content type="application/xml">
<m:properties>
<d:DerbyNameId m:type="Edm.Int32">29530</d:DerbyNameId>
<d:Name m:type="Edm.String">Vicious</d:Name>
<d:League m:type="Edm.String">D-Nation</d:League>
<d:DateAdded m:type="Edm.DateTime">2010-01-15T00:00:00</d:DateAdded>
```