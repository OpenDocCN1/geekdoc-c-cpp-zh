```
<body>
    <form id="form1" runat="server">
    <div class="top">
    <h1 class="Professional C# 2012 Demo Web Applications</h1>
    </div>
    <div class="top2">
    <asp:ContentPlaceHolder ID="topContent" runat="server">
    </asp:ContentPlaceHolder>
    </div>
    <div class="left">
    <!-- Navigation Controls -->
    <asp:ContentPlaceHolder ID="leftContent" runat="server">
    <ul>
    <li>
    <ul>
    <li>Reserve Room</li>
    <li>Show Rooms</li>
    </ul>
    </li>
    <li>About</li>
    </ul>
    </nav>
    </asp:ContentPlaceHolder>
    </div>
    <div class="main">
    <asp:ContentPlaceHolder ID="mainContent" runat="server">
    </asp:ContentPlaceHolder>
    </div>
    <div class="bottom">
    <div class="innovation">
    <div>http://www.wrox.com/</div>
    </div>
    </div>
    </form>
    </body>
    </html>
```

As shown in Figure 40-5, the design view of Visual Studio shows the look of the page, along with the CSS file that is applied to the master page.

![](bbox=[0.1, 0.65, 0.75, 0.9])