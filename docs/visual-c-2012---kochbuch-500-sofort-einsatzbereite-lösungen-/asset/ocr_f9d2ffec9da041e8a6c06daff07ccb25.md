```
config.SetEntitySetAccessRule("Products", EntitySetRights.All);
config.DataServiceBehavior.MaxProtocolVersion = DataServiceProtocolVersion.V2;
```

HINWEIS: Im Normalfall sollten Sie mit den erteilten Zugriffsrechten nicht ganz so sorglos umgehen, mit obiger Einstellung ist auch das Löschen von Daten kein Problem, und wie Sie gesehen haben, braucht es nicht einmal einen extra Client um mit den Daten arbeiten zu können, der Webbrowser genügt vollkommen.

Dies ist auch gleich das Stichwort: Starten Sie ruhig einmal das Projekt und geben Sie folgende Parameter im Browser an:

```
http://localhost:27696/WcfDataService1.svc/Products
```

Sie sollten jetzt eine XML-Ansicht der Artikel aus unserer Datenbank erhalten:

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<feed xml:base="http://localhost:27696/WcfDataService1.svc/" xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices" xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" xmlns="http://www.w3.org/2005/Atom">
  <title type="text">Products</title>
  <id>http://localhost:27696/WcfDataService1.svc/Products</id>
  <updated>2011-03-09T21:18:56Z</updated>
  <link rel="self" title="Products" />
  <entry>
    <id>http://localhost:27696/WcfDataService1.svc/Products(3)</id>
    <title type="text"></title>
    <updated>2010-03-09T21:18:56Z</updated>
    <author>
      <name />
    </author>
    <link rel="edit" title="Product" href="Products(3)" />
    <link rel="http://schemas.microsoft.com/ado/2007/08/dataservices/related/Category" type="application/atom+xml;type=entry" title="Category" href="Products(3)/Category" />
    <link rel="http://schemas.microsoft.com/ado/2007/08/dataservices/related/Order_Details" type="application/atom+xml;type=feed" title="Order_Details" href="Products(3)/Order_Details" />
    <link rel="http://schemas.microsoft.com/ado/2007/08/dataservices/related/Supplier" type="application/atom+xml;type=entry" title="Supplier" href="Products(3)/Supplier" />
    <category term="NorthwindModel.Product" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme" />
    <content type="application/xml">
      <m:properties>
        <d:ProductID m:type="Edm.Int32">3</d:ProductID>
        <d:ProductName>Aniseed Syrup</d:ProductName>
        <d:SupplierID m:type="Edm.Int32">1</d:SupplierID>
        <d:CategoryID m:type="Edm.Int32">2</d:CategoryID>
        <d:QuantityPerUnit>12 - 550 ml bottles</d:QuantityPerUnit>
        <d:UnitPrice m:type="Edm.Decimal">10.0000</d:UnitPrice>
        <d:UnitsInStock m:type="Edm.Int16">13</d:UnitsInStock>
        <d:UnitsOnOrder m:type="Edm.Int16">70</d:UnitsOnOrder>
        <d:ReorderLevel m:type="Edm.Int16">25</d:ReorderLevel>
        <d:Discontinued m:type="Edm.Boolean">false</d:Discontinued>
      </m:properties>
    </content>
  </entry>
</feed>
```

Eventuell kann Ihnen der Browser auch eine Feed-Anzeige präsentieren, die uns allerdings hier nicht weiterhilft: