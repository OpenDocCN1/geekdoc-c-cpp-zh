To perform the same trick with output caching, you simply need to set the SqlDependency property with the database dependency name and the table name, separated by a colon:

```
<%@ OutputCache Duration="600" SqlDependency="Northwind:Products" VaryByParam="none" %>

```

The same technique works with the SqlDataSource and ObjectDataSource controls:

```
<asp:SqlDataSource EnableCaching="True" SqlCacheDependency="Northwind:Products" ... />

```

> Note : ObjectDataSource doesn't support built in caching for Custom types such as the one in our example. It only supports this feature for DataSets and DataTables.

Just to make a sample check run the SQL Server profiler and see that does the SQL actually hit the database after the first run.

# What is Post Cache substitution?

Post cache substitution is used when we want to cache the whole page but also need some dynamic region inside that cached page. Some examples like QuoteoftheDay, RandomPhotos, and AdRotator etc. are examples where we can implement Post Cache Substitution.

Post-cache substitution can be achieved by two means :

+   Call the new Response.WriteSubstitution method, passing it a reference to the desired substitution method callback.

+   Add a <asp:Substitution> control to the page at the desired location, and set its methodName attribute to the name of the callback method.

```
private static string GetDateToString(HttpContext context)
{
    return "<b>" + DateTime.Now.ToString() + "</b>";
}

```

![](bbox=[0.05, 0.58, 0.95, 0.65])

```
protected void Page_Load(object sender, EventArgs e)
{
    Response.Write("This date is cached with the page: ");
    Response.Write(DateTime.Now.ToString() + "<br />");
    Response.Write("This date is now: ");
    Response.WriteSubstitution(new
    HttpResponseSubstitutionCallback(GetDateToString));
}

```

Figure 5.5 : “Writesubstitution” in action

You can see we have a static function here “GetDateToString()”. We pass the response substitution callback to the “WriteSubstitution” method. So now when ASP.NET page framework retrieves the