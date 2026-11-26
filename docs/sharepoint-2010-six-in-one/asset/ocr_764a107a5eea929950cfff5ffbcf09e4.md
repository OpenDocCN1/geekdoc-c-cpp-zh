the server that can be assigned to a client object. As when creating a new SPContext object using the server object model, using the CSOM you must also create a new context object by passing in the URL of the SharePoint site you wish to use. For instance, Listing 8-14 creates a new context object that is connected to the marketing department's site on the intranet. (This and the following three listings can be downloaded from Wrox.com, where they are identified as part of the CSOM.cs code block.) The listing creates a Web object, but that object will remain empty unless a request is made to the server to populate it with information about the site. This can be done using the Load() method of the ClientContext object. Although the code is telling SharePoint that it wants information about the marketing site assigned to the marketingSubsite object, the object will not actually be populated until the ExecuteQuery() method of the context object is executed, at which point a call to the server is made. When the proxy class receives a response from the server, it will populate the marketingSubsite object with property information, such as the name of the site.

# LISTING 8-14: Creating the ClientContext (CSOM.cs)

```
ClientContext ctx = new ClientContext("http://intranet/sites/marketing");
Web marketingSubsite = ctx.Web;
ctx.Load(marketingSubsite );
ctx.ExecuteQuery();
string siteTitle = marketingSubsite.Title;
```

Keep in mind, however, that only the specific information requested will be populated when the query is executed. For instance, trying to access the collection lists that are inside the marketing site will return an error unless that collection has been retrieved from the server as well, as in Listing 8-15.

# LISTING 8-15: Getting List Data (CSOM.cs)

```
ListCollection lists = marketingSubsite.Lists;
ctx.Load(lists);
ctx.ExecuteQuery();
```

To update objects, you must call the Update() method on them, much as you would when using the server object model. However, as with retrieving information, the update will not actually take place on the server until the ExecuteQuery() method is executed. For instance, Listing 8-16 demonstrates how you can update the title of a site.

# LISTING 8-16: Updating Site Data (CSOM.cs)

```
marketingSubsite.Title = "New Title";
marketingSubsite.Update();
ctx.ExecuteQuery();
string newTitle = marketingSubsite.Title;
```