+   - Likewise, the doSearch() method is annotated with @RequestMapping to declare that it will handle HTTP POST requests. It uses an IndexService to find matching JarFiles. It places whatever is found into the model and then returns searchResults as the logical name of the view to display the results.

+   - As for the IndexService, it is an instance variable that is annotated with @Autowired so that Spring will automatically inject it with a matching bean (which we expect will be the service published by the index bundle).

Regarding the showSearchForm() and doSearch() methods, both return a String containing the logical name of a view to display in the user’s browser after the request has been handled. We’ll see how that logical view name is mapped to an actual view soon. But first, let’s take a look at the two JSP files that define those views.

# ## Creating the Web Views

When an HTTP GET request arrives for SearchController, the showSearchForm() method handles the request by returning searchForm. This value is a logical view name that is ultimately mapped to the actual view implementation. /WEB-INF/jsp/searchForm.jsp:

```
Download dwm/app/src/main/webapp/WEB-INF/jsp/searchForm.jsp

<html>
<head>
<title>Dude, Where's My JAR?</title>
</head>

<body>
<h2>Dude, Where's My JAR?</h2>
<form method="POST" action="search.htm">
<input type="text" name="searchString"/>&nbsp;
<input type="submit" value="Search"/>
</form>
</body>
</html>
```

This JSP file contains a simple form that asks the user to enter a search string and then submits the entry, via HTTP POST, to /search.htm.

That’s where the doSearch() method steps in. After it has finished collecting matching JarFiles from the index service, it returns searchResults, a logical view name corresponding to /WEB-INF/jsp/searchResults.jsp.