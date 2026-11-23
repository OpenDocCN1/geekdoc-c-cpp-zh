# # Compilation

One of the big advantages that ASP.NET has over other Web development tools is that it uses compiled code. You can observe the effects of the compilation process when you navigate to a page the first time after an update; it will take noticeably longer because the page is being parsed and compiled. When an ASP.NET page is hit for the first time, the request is passed to the ASP.NET page parser, which takes the markup for the page and converts it into a VB class (see Figure 21-13). ASP.NET then compiles the class (and the code-behind if you are using a Web site project) and caches the DLL in the Framework folders. Subsequent requests for the page will use the compiled code from the cached DLL. If an updated version of the page is deployed, the dynamic compilation process will be repeated.

![](bbox=[0.1, 0.25, 0.6, 0.55])

FIGURE 21-13

If you are using the Web site project model, ASP.NET allows you to precompile your site (both Web pages and code) prior to deployment, thus avoiding the cost of dynamic compilation. This is discussed further in the next section.

# # Deployment

Like many other areas of .NET and Visual Studio, you have several options when it is time to deploy your website to the server on which it will be hosted.

If you have network access to the server, you can just copy the required files using Windows Explorer. If you are using the Web site project model and you haven't precompiled your site, you copy the VB source code files to the server; otherwise, you will not.

The next option (traditionally the most common) is to copy the files via FTP. Several available programs make this easy. If you are using the Web site project model, you can use the Copy Web Site utility built into Visual Studio. Just select Website → Copy Web Site from the main menu.

Another option for those using the Web site project model is the Publish Web Site utility. This utility precompiles the content of the website and then copies the output to a directory or server location that you specify. You can publish directly as part of the precompilation process or you can precompile locally and