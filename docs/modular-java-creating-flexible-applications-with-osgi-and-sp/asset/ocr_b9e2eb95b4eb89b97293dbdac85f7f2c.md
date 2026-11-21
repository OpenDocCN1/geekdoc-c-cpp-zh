```
.label {
 text-align:right;
 font-weight:bold;
}

.pomDependency {
 font-family:monospace;
 whitespaces:pre;
 border-top: 1px solid black;
 border-bottom: 1px solid black;
}
```

Now all of the web artifacts are in place, and we’re almost ready to build the fragment and try using it. But first we need to make sure that we’re building a fragment and not a regular bundle.

# Specifying the Fragment Host

Up until now, most of the what we’ve done in this chapter has been typical web design work. We’d probably create CSS and HTML files, work with JavaScript, and design logo graphics for any web application we create, whether we’re working with OSGi or not.

But now, before we can build the fragment, we need to finally do the one little bit of OSGi-related work that will make this bundle a fragment bundle. We need to specify the Fragment-Host: in the osgi.bnd file:

```
# Use this file to add customized Bind instructions for the bundle
#
```

```
Fragment-Host: com.dudewheresmyjar.web
```

In this case, we’ve specified that the fragment will be hosted by the bundle whose symbolic name is com.dudewheresmyjar.web. That just happens to be the symbolic name of our web bundle. Consequently, when we deploy the fragment along with the web bundle (as shown in Figure 8.2, on the next page), the JSP, CSS, and image files in the bundle will be merged into the web bundle at runtime—as if they were in the web bundle all along.

Again, Fragment-Host: is all you need (aside from the obligatory Bundle-SymbolicName: header) to create a fragment bundle. Now let’s build it and try it.