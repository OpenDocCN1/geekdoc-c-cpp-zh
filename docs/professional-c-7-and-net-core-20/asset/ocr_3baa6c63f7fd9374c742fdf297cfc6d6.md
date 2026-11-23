![](bbox=[0.156, 0.086, 0.792, 0.626])

FIGURE 30-5

# Sample Application

The sample application contains an entry page where all the features shown by the application can easily be accessed using HTML links:

```
app.Run(async (context) =>
{
    string[] lines = new[]
    {
        @"<ul>",
        @"<li><a href=""//localhost.html"">Static Files</a> - requires "" +
        @"Microsoft.AspNet.StaticFiles"/>",
        @"<li>Request and response",
        @"<ul>",
        @"<li><a href=""//RequestAndResponse*"">Request and Response</a></li>",
        @"<li><a href=""//RequestAndResponse/Headers*"">Headers</a></li>",
        @"<li><a href=""//RequestAndResponse/add?x=3&y=4*"">Add?x=3&y=4</a></li>",
```