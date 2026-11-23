```
Host: 127.0.0.1:13617
Content-ID: 18

--changeset_bc1382a-aceb-400b-9d19-d2cee0e13b7
Content-Type: application/http
Content-Transfer-Encoding: binary

MERGE http://127.0.0.1:13617/RestaurantDataService.svc/Menus(2) HTTP/1.1
Host: 127.0.0.1:13617
Content-ID: 19
Content-Type: application/atom+xml;type=entry
Content-Length: 965

<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<entry xmlns:mlns=d:http://schemas.microsoft.com/ado/2007/08/dataservices"
xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata"
xmlns:t="http://www.w3.org/2005/Atom"
category term="RestaurantModel.Menu" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme"
<title />
<author>
<name />
</author>
<updated>2009-08-01T19:17:43.4741882Z</updated>
<id>http://127.0.0.1:13617/RestaurantDataService.svc/Menus(2)</id>
<content type="application/xml">
<m:properties>
<d:Active m:type="Edm.Boolean">true</d:Active>
<d:Description m:type="Edm.String">Lean and tender 8 oz. sirloin seasoned perfectly
with our own special seasonings and topped with seasoned
butter.
</d:Description>
<d:Id m:type="Edm.Int32">2</d:Id>
<d:Name m:type="Edm.String">Sirloin Steak</d:Name>
<d:Price m:type="Edm.Decimal">44.0</d:Price>
</m:properties>
</content>
</entry>
--changeset_bc1382a-aceb-400b-9d19-d2cee0e13b7--
--batch_24446a55-9e6f-4e68-853d-cd5c1d8c8bd--
```

# SUMMARY

In this chapter, you've seen the features of WCF Data Services. WCF Data Services brings the data model from the ADO.NET Entity Framework across multiple tiers. The technology that this is based on is WCF, by using connections, stateless communication sending AtomPub or JSON queries.

You've not only seen the server-side part of this technology but also the client-side part, where change information is tracked inside a data service context. The client-side part of WCF Data Services implements a LINQ provider, so you can create simple LINQ requests that are converted to HTTP GET/POST/PUT/DELETE requests.