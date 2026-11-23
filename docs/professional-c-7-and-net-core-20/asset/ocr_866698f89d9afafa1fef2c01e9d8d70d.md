```
[FromBody]BookChapter chapter)
{
//...
```

You can also write XML comments to the action methods of the controllers, and this will show up with the help pages. Of special interest is the response element that is used by Swagger to give more information about the possible outcome of the method (code file Async/BooksServiceSample/Controllers/BookChaptersController.cs):

```
/// <summary>
/// Creates a BookChapter
/// </summary>
/// <remarks>
/// Sample request:
/// POST api/bookchapters
/// {
/// Number: 42,
/// Title: "Sample Title*",
/// Pages: 98
/// }
/// </remarks>
/// <param name="chapter">/param>
/// <returns name="chapter">newly created book chapter</returns>
/// <response code="201">Returns the newly created book chapter</response>
/// <response code="400">if the chapter is null</response>
[HttpPost]
[ProducesResponseType(typeof(BookChapter), 201)]
[ProducesResponseType(400)]
public async Task<IActionResult> PostBookChapterAsync(
[FromBody]BookChapter chapter)
{
//...
```

To generate XML documentation from the XML comments, you need to enable the Build configuration of the Project Settings and select the XML Documentation File check box as shown in Figure 32-4. This setting specifies the DocumentationFile setting in the project configuration file (project file Async/BooksServiceSample/BooksServiceSample.csproj):

```
<PropertyGroup>
<DocumentationFile>..\docs\BooksServiceSample.xml</DocumentationFile>
</PropertyGroup>
```

Swagger now also needs to be configured to use this generated XML documentation file when invoking the AddSwaggerGen method (code file Async/BooksServiceSampleHost/Startup.cs):

```
services.AddSwaggerGen(options =>
{
options.IncludeXmlComments(*../docs/BooksServiceSample.xml*);
options.SwaggerDoc("v2", new Info
{
Title = "Books Service API",
Version = "v2",
Description = "Sample service for Professional C# 7",
```