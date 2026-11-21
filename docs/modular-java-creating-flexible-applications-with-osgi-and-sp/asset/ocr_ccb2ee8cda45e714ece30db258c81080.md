# # Setting Up the Fragment Project

Because fragments are just a special kind of bundle, we can use Pax Construct's pax-create-bundle command to set up our fragment project:

```
dwmj5% pax-create-bundle -p dwmj.web -n ui -v 1.0.0-SNAPSHOT \
? --Directory=false -Dinternals=false
[INFO] Scanning for projects...
...
[INFO]
-------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 22:15:12 CDT 2009
[INFO] Final Memory: 10M/19M
-------------------------------------------------------------
dwmj5%
```

As always, the -p, -n, and -v parameters specify the bundle's base package, name, and version (respectively). But notice the double dash (--) and the two items that follow it. The double dash indicates that all parameters that follow are Maven parameters (and not for pax-create-bundle).

In this case, I am using the double dash to set two properties used by the Maven archetype that works under the covers of pax-create-bundle. By setting the interface property to false, I am telling the archetype to not create the sample OSGi service interface. Similarly, setting internals to false tells the archetype not to create the same code in the internals package. Our user interface fragment won't be needing any of that stuff.

In fact, since the fragment will contain only web artifacts like JSP, CSS, and image files, we won't need any Java content created at all. Therefore, the package name given with the -p parameter is irrelevant. But, pax-create-bundle considers it a mandatory parameter, so I had to provide it.

Now let's add some web content to the user interface (UI) fragment.

# ## Adding Web Files

The web bundle had only three JSP files—one in the root (the index.jsp welcome file) and two in WEB-INF/jsp (a search form page and a search results page). The index.jsp file does nothing more than redirect requests for the application root to the search page and has no look and feel aspect for it. So, it's fine where it is. But we'll need to move the other two JSP files into the UI fragment.