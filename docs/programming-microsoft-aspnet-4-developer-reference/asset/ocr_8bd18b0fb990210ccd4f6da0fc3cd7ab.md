hostSecurityPolicyResolverType attribute and consists of a type derived from the system's HostSecurityPolicyResolver type. I'll return to CAS for ASP.NET 4 applications in Chapter 19. You can find some good literature about this topic at http://msdn.microsoft.com/en-us/library/dd894947%28VS.100%29.aspx.

# The <urlMappings> Section

The <urlMappings> section contains a list of mappings between fake URLs and real endpoints in the application. Here's a quick example that is worth a thousand words:

```
<urlMappings enabled="true">
    <add url="~/Main.aspx" mappedUrl="~/default.aspx?tab=main" />
</urlMappings>
```

The url attribute indicates the URL that users request from their browser. The mappedUrl attribute indicates the corresponding URL that is passed on to the application. Both URLs are application-relative. In addition to the <add> node, the <urlMappings> section also supports the <remove> and <clear> nodes.

> Note The <urlMappings> section was introduced as the declarative counterpart of the RewritePath method defined on the HttpContext class. In ASP.NET 4, the URL-rewriting API has been further improved with the introduction of routing. You might want to choose the new routing API as your first option in an ASP.NET 4 application. (I'll cover routing in the next chapter.)

# The <webControls> Section

The <webControls> section contains only the clientScriptsLocation attribute that specifies the default path to ASP.NET client script files. These files are included in the HTML code generated for .aspx pages when these pages require client-side functionalities such as smart navigation and client-side control validation.

```
<webControls clientScriptsLocation="/aspnet_client/(0)/(1)/" />
```

The preceding code snippet represents the default contents of the <webControls> section. The content of clientScriptsLocation, properly expanded, is the URL used for searching scripts to be included. The aspnet_client directory is automatically created under the Web server's root when you install ASP.NET. The two placeholders in the string represent subdirectories whose name might change in future versions of ASP.NET. The first placeholder is always set to system.web. The second placeholder expands to a subdirectory name based on the version of the .NET Framework.