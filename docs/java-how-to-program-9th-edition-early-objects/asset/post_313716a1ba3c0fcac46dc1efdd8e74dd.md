
see Chapter 6 of the Java EE 6 tutorial at download.oracle.com/javaee/6/tutorial1/doc/ and Chapter 5 of the JSF 2.0 specification at bit.ly/1yJSF205pec.

## 29.4.3 Building the WebTime JSF Web App in NetBeans

We'll now build the webTime app from scratch using NetBeans.

### Creating the JSF Web Application Project

Begin by opening the NetBeans IDE and performing the following steps:

- 1. Select File > New Project... to display the New Project dialog. Select Java Web in the Categories pane, Web Application in the Projects pane and click Next >.
- 2. In the dialog's Name and Location step, specify WebTime as the Project Name. In the Project Location field, specify where you'd like to store the project (or keep the default location). These settings will create a WebTime directory to store the project's files in the parent directory you specified. Keep the other default settings and click Next >.
- 3. In the dialog's Server and Settings step, specify GlassFish Server 3 as the Server and Java EE 6 Web as the Java EE Version (these may be the default). Keep the default Context Path and click Next >.
- 4. In the dialog's Frameworks step, select JavaServer Faces, then click Finish to create the web application project.

### Examining the NetBeans Projects Window

Figure 29.7 displays the Projects window, which appears in the upper-left corner of the IDE. This window displays the contents of the project. The app's XHTML documents are placed in the Web Pages node. NetBeans supplies the default web page index.xhtml that will be displayed when a user requests this web app from a browser. When you add Java source code to the project, it will be placed in the Source Packages node.

![](img/7bdfb16b216e105fe58410de9f72b932_1283_0.png)

Fig. 29.7 | Projects window for the WebTime project.

### Examining the Default index.xhtml Page

Figure 29.8 displays index.xhtml—the default page that will be displayed when a user requests this web app. We refactored the code to match our coding conventions. When this file is first created, it contains elements for setting up the page, including linking to the page's style sheet and declaring the JSF libraries that will be used. By default, NetBeans does not show line numbers in the source-code editor. To view the line numbers, select View > Show Line Numbers.

![](img/7bdfb16b216e105fe58410de9f72b932_1284_0.png)

### Editing the h:head Element's Contents

Modify line 7 of Fig. 29.8 by changing the title element's content from "Facelet Title" to "Web Time: A Simple Example". After the closing </title> tag, press Enter, then insert the meta element

```
<meta http-equiv="refresh" content="60" />
```

which will cause the browser to refresh this page once per minute. As you type, notice that NetBeans provides a code-completion window to help you write your code. For example, after typing "meta" and a space, the IDE displays the code-completion window in Fig. 29.9, which shows the list of valid attributes for the starting tag of a meta element. You can then double click an item in the list to insert it into your code. Code-completion support is provided for XHTML elements, JSF elements and Java code.

![](img/7bdfb16b216e105fe58410de9f72b932_1284_1.png)

### Editing the h:body Element's Contents

In the h:body element, replace "Hello! from Facelets" with the h1 header element

```
<h1>Current time on the web server: </h1>
```

Don't insert the expression #{webTimeBean.time} yet. After we define the WebTimeBean class, we'll come back to this file and insert this expression to demonstrate that the IDE provides code-completion support for the Java classes you define in your project.

### Defining the Page's Logic: Class WebTimeBean

We'll now create the WebTimeBean class—the @ManagedBean class that will allow the JSF page to obtain the web server's time. To create the class, perform the following steps:

- 1. In the NetBeans Projects tab, right click the WebTimeBean project's Source Packages node and select New > Other... to display the New File dialog.
- 2. In the Categories list, select JavaServer Faces, then in the File Types list select JSF Managed Bean. Click Next >.
- 3. In the Name and Location step, specify WebTimeBean as the Class Name and webtimebean as the Package, then click Finish.

NetBeans creates the WebTimeBean.java file and places it within the webtimebean package in the project's Source Packages node. Figure 29.10 shows this file's default source code displayed in the IDE. At line 16, notice that NetBeans added the @RequestScoped annotation to the class—this indicates that an object of this class exists only for the duration of the request that's being processed. (We'll discuss @RequestScoped and other bean scopes in more detail in Section 29.8.) We did not include this annotation in Fig. 29.6, because all JSF beans are request scoped by default. Replace the code in Fig. 29.10 with the code in Fig. 29.6.

![](img/7bdfb16b216e105fe58410de9f72b932_1285_0.png)

Fig. 29.10 | Default source code for the WebTimeBean class.

### Adding the EL Expression to the index.xhtml Page

Now that you've created the webTimeBean, let's go back to the index.xhtml file and add the EL expression that will obtain the time. In the index.xhtml file, modify the line

```
<h1>Current time on the web server: </h1>
```

by inserting the expression #{webTimeBean.time} before the h1 element's closing tag. After you type the characters # and {, the IDE automatically inserts the closing }, inserts the cursor between the braces and displays the code-completion window. This shows various items that could be placed in the braces of the EL expression, including the webTimeBean object (of type webTimeBean). To insert webTimeBean in the code, you can type the object's name or double click it in the code-completion window. As you type, the list of items in the code-completion window is filtered by what you've typed so far.

When you type the dot ( . ) after webTimeBean, the code-completion window reappears, showing you the webTimeBean methods and properties that can be used in this context (Fig. 29.11). In this list, you can double click the time property, or you can simply type its name.

![](img/7bdfb16b216e105fe58410de9f72b932_1286_0.png)

Fig. 29.11 | NetBeans code-completion window for the webTimeBean object.

### Running the Application

You've now completed the WebTime app. To test it, right click the project's name in the Projects tab and select Run from the pop-up menu. The IDE will compile the code and deploy (that is, install) the WebTime app on the GlassFish application server running on your local machine. Then, the IDE will launch your default web browser and request the WebTime app's default web page (index.xhtml). Because GlassFish is installed on your local computer, the URL displayed in the browser's address bar will be

```
http://localhost:8080/webTime/
```

where 8080 is the port number on which the GlassFish server runs by default. Depending on your web browser, the http:// may not be displayed (Fig. 29.5).

### Debugging the Application

If there's a problem with your web app's logic, you can press <Ctrl> F5 to build the application and run it in debug mode—the NetBeans built-in debugger can help you troubleshoot applications. If you press F6, the program executes without debugging enabled.

### Testing the Application from Other Web Browsers

After deploying your project, you can test it from another web browser on your computer by entering the app's URL into the other browser's address field. Since your application resides on the local file system, GlassFish must be running. If you've already executed the application using one of the techniques above and have not closed NetBeans, GlassFish will still be running. Otherwise, you can start the server from the IDE by opening the Services tab (located in the same panel as the Projects), expanding the Servers node, right clicking GlassFish Server 3 and selecting Start. Then you can type the URL in the browser to execute the application.
