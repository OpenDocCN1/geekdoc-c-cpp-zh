```
<Schema xmlns="http://docs.oasis-open.org/odata/ns/edm"
	Namespace="DoFactory">
	<EntityContainer Name="Container">
		<EntitySet Name="Books" EntityType="BooksDataService.Models.Book">
			<NavigationPropertyBinding Target="Chapters" Path="Chapters"/>
		</EntitySet>
		<EntitySet Name="Chapters">
			<NavigationPropertyBinding Target="BooksDataService.Models.BookChapter"/>
			<NavigationPropertyBinding Target="Books" Path="Book"/>
		</EntitySet>
	</EntityContainer>
</Schema>
</edmx:DataServices>
</edmx:Edmx>
```

OData offers powerful query options that are supported by ASP.NET Core Web API. The OData specification allows passing parameters to the server for paging, filtering, and sorting. Let's get into these.

Each book has multiple results. With a URL query, it's also possible to just get the Title of the book:

```
http://localhost:5000/odata/Books(1)/Title
```

You can also use a relation to retrieve the book chapters:

```
http://localhost:5000/odata/Books(1)/Chapters
```

To return the number of book chapters in the database, you can use the $count function:

```
http://localhost:5000/odata/Chapters/$count
```

To return only a limited number of entities to the client, the client can limit the count using the $top parameter. This also allows paging by using $skip; for example, you can skip 3 and take 3:

```
http://localhost:5000/odata/Books?$top=3&$skip=3
```

There are many more named parameters for the Queryable attribute to restrict the query—for example, the maximum skip and top values, the maximum expansion depth, and restrictions for sorting.

To filter the requests based on properties of the Book type, the $filter option can be applied to properties of the Book. To filter only the books that are from the publisher Wrox Press, you can use the eq operator (equals) with $filter:

```
http://localhost:5000/odata/Books?$filter=Publisher eq 'Wrox Press'
```

You can use !t (less than) and gt (greater than) logical operators as well. This request returns only chapters with an id larger than 40:

```
http://localhost:5000/odata/Books(1)/Chapters?filter=id gt 40
```

To request a sorted result, the $orderby option defines the sorting order. Adding the desc keyword makes the sorting in descending order:

```
http://localhost:5000/odata/Book(2)/Chapters?$orderby=Title desc
```

All these query functions need to be explicitly enabled. You can enable OData functions and limits by applying the EnableQuery attribute on an action method, or globally by using IRouteBuilder extension methods. With the following code snippet, the EnableQuery attribute is applied to an action method. Here, the AllowedQueryOptions property is set to the enum value AllowedQueryOptions.All. You can also define a parameter of type ODataQueryOptions that you can check for the query options sent via the URL request and validate it programmatically:

```
[EnableQuery(AllowedQueryOptions = AllowedQueryOptions.All)]
public IQueryable<Book> Get(ODataQueryOptions options)
{
	ODataValidationSettings settings = new ODataValidationSettings()
	{
		
```