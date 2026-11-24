Using a CDN is also beneficial because it increases the likelihood that the browser cache already contains a resource that might have been referenced using the same URL by other sites using the same CDN. The perfect example of a file that would greatly benefit users when put on a CDN is the one mentioned a moment ago—the jQuery library. You won't benefit much, on the other hand, from placing on a CDN files that only one application uses.

# Reasons for Minifying a Script File

A golden rule of Web site performance optimization says that once you have minimized the impact of static files (scripts, style sheets, and images), you're pretty much done. In addition to the time and distance of the download, the size also matters—the smaller, the better.

You can use Gzip compression on the Web server to serve any resources quickly. Regular pages, including ASP.NET pages, are often returned gzipped, but the same doesn't always happen for other static resources such as scripts and style sheets. Images on the other side are often already compressed (PNG, JPG, GIF), and any attempt to further compress them results in waste of time rather than an improvement.

Beyond this, consider that script files are rich with white spaces and blanks. Simply removing these characters can cut a significant percentage of software fat out of the file. This is just what minifiers are for.

A minifier is a tool that parses a given script file and rewrites it in a way that is functionally equivalent to the original but devoid of any unnecessary characters. The jQuery library is commonly served in its minified form. A minified script file is nearly impossible to read or understand for a human, so I don't recommend using minified files during development.

Microsoft released a minifier tool; you can get it at http://aspnet.codeplex.com/releases/view/40584. This tool can work on script and CSS files. Also, in addition to removing white spaces and blanks, it safely attempts to reduce curly brackets and to make variable names shorter.

![](bbox=[0.08, 0.69, 0.13, 0.73])

Note You might want to look at build-time minifier tools such as Chirpy because having to manually minify several files can be a bit of a pain. See http://chirpy.codeplex.com.

# Localized Scripts

Like other Web resources, scripts can be subject to localization. At the very end of the day, a script is a relatively long string of text, so there's really nothing that prevents you from embedding a script into the application resources along with a plain RESX file.