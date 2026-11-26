```
<div id="s4-ribbonrow" class="s4-pr s4-ribbonrowhidetitle">
    <div id="s4-ribboncont">
        <SharePoint:SPRibbon
            runat="server"
            PlaceholderElementId="RibbonContainer"
            CssClass="s4-tr">
            <SharePoint:SPRibbonPeripheralContent runat="server"
                Location="TabRowLeft"
                CssClass="ms-
siteactionscontainer s4-notdlg">
                <span class="ms-siteactionsmenu" id="siteactiontd">
                    <span class="ms-SiteActions" runat="server"
                        accesskey="<%$Resources:wss,tb_SiteActions_AK%>"
                        id="SiteActionMenuMain_PrefixHtml">
                        <span>
                            <div class="ms-core-suiteLink">
                                <CustomTemplate>
                                    <SharePoint:FeatureMenuTemplate runat="server"
                                        FeatureScope="Site"
                                        Location="Microsoft.SharePoint.StandardMenu"
                                        GroupId="SiteActions"
                                        UseShortId="true">
                                        <SharePoint:MenuItemTemplate runat="server"
                                            Id="MenuItem_EditPage"
                                            Text="<%$Resources:wss,siteactions_editpage%>"
                                            Description="<%$Resources:wss,siteactions_editpagedescription%>"
                                            ImageUrl="/_layouts/images/siteactions_editpage.png"
                                            MenuGroupId="100"
                                            Sequence="110"
                                            ClientOnClickNavigateUrl="javascript:ChangeLayoutMode(false);" />
                                        <SharePoint:MenuItemTemplate runat="server"
                                            Id="MenuItem_TakeOffline"
                                            Text="<%$Resources:wss,siteactions_takeoffline%>"
                                            Description="<%$Resources:wss,siteactions_takeofflinedescription%>"
                                            ImageUrl="/_layouts/images/connecttosworkspace32.png"
                                            MenuGroupId="100"
                                            Sequence="120" />
                                        <SharePoint:MenuItemTemplate runat="server"
                                            Id="MenuItem_CreatePage"
                                            Text="<%$Resources:wss,siteactions_createpage%>"
                                            Description="<%$Resources:wss,siteactions_createpagedesc%>"
                                            ImageUrl="/_layouts/images/NewContentPageEH.png"
                                            MenuGroupId="200"
                                            Sequence="210"
                                            UseShortId="true"
                                            ClientOnClickScriptContainingPrefixedUrl="if
                                                (LaunchCreateHandler('Page')) {"
                                            OpenCreateWebPageDialog("'site/_layouts/createwebpage.aspx' ")
                                            PermissionString="AddListItems, EditListItems"
                                            PermissionMode="all" />
```