```
<SharePoint:DelegateControl ControlId="GlobalSiteLink2" Id="GlobalDelegate2"
    Scope="Farm" runat="server" />
<spn>
    <span class="q4-dev-dashboard">
        <SharePoint:DeveloperDashboardLauncher
            Id="DeveloperDashboardLauncher"
            NavigateUrl="javascript:ToggleDeveloperDashboard() "
            runat="server"
            ImageUrl="_layouts/images/fgimg.png"
            Text="<%$Resources:wss,multipages_launchdevdasht_text%>"
            OffsetX="0"
            OffsetY="222"
            Height="16"
            Width="16" />
    </span>
</spn>
</SharePoint:SPRibbonPeripheralContent>
</SharePoint:SPRibbon>
</div>
```

You can make many changes to the Ribbon to enable additional functionality for your users. The main thing you might want to change with the Ribbon is its position on the page. In the out-of-the-box master pages, the Ribbon is pinned to the top of the browser window and does not move when you scroll the content. You can make changes by breaking apart the individual controls of the Ribbon code and determining how you want those to appear and function.

# TOOLS FOR WORKING WITH SHAREPOINT MASTER PAGES

You can work with SharePoint Server 2010 master pages in many ways, and you should use the tool that you’re most comfortable with. The preferred software programs for working with SharePoint to customize your master pages are SharePoint Designer or Visual Studio. Which one you choose is up to you. This section examines the major differences in working with the two tools on your master pages for SharePoint 2010, and how you can work with both of them to deploy your solutions.

# SharePoint Designer

SharePoint Designer 2010 is the program that many people use to work with the master page to make customizations. Using this software you will gain the added features for working with SharePoint Server 2010. These features allow you to choose a method of working that best suits your level of knowledge and comfort.

In this software you have the options of working with SharePoint master pages using a What You See Is What You Get (WYSIWYG) method. The visual editing of a SharePoint master page allows people who are unfamiliar with .NET master page code construction to perform successful edits to their site.

As in many web-editing software programs, with SharePoint Designer 2010 you are also able to select from three different view options: Code, Design, or Split View. These options allow you to customize your SharePoint 2010 editing experience. In Figure 4-10 you can see the master page opened in Split View edit mode in SharePoint Designer 2010.