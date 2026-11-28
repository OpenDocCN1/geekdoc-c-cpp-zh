```
<asp:ContentPlaceHolder ID="Head" runat="server" />
</head>

<body>
<div class="page">
<div id="header">
<div id="title">
<h1>Get Organized</h1>
</div>

<div id="logindisplay">
<% Html.RenderPartial("LogonUserControl"); %>
</div>

<div id="menucontainer">
<ul id="menu">
<li>Html.MenuItem("Home", "Index", "Home")%</li>
<li>Html.MenuItem("My Todos", "Index", "Todo")%</li>
<li>Html.MenuItem("Thoughts", "Index", "Thought")%</li>
<li>Html.MenuItem("Process Thoughts", "Process Thoughts", "Thought")%</li>
</ul>
</div>

<div id="main">
<asp:ContentPlaceHolder ID="MainContent" runat="server" />

<div id="footer">
GetOrganized &copy; Copyright 2010
</div>
</div>
</div>
</body>
</html>
```

First we make sure to paste the contents _above_ the ContentPlaceHolder with the ID TitleContent on line 16. Put it above so that any jQuery placed in the head ContentPlaceHolder executes correctly. Then rename this placeholder to head on line 21 to ensure that our existing views continue to work properly. We replace the default title on every page with GetOrganized on line 29. MenuItemHelper, which generates a menu of links, is another cool thing we get with this template. We can add all the links to our existing controllers to the menu on line 38. The site is now looking spiffy, as shown in Figure 6.3, on the next page.

Before we move on, let's touch up our site's home page by modifying the View/Home/Index.aspx. We'd like to add some more obvious links to the