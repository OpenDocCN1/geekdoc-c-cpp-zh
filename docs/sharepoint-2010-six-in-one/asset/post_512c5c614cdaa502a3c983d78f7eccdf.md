
Once the User Profile Synchronization Service is started, it will be time to set up a synchronization connection inside SharePoint. Go back into the administration screen for the User Profile Service.

SharePoint 2010 has numerous navigation improvements. However, navigating to the various administration sites can become tedious. On the Central Administration homepage, add a link to the Manage Profile Service page to the Resources link library. The management screen is attached to a particular service application. Inspect the query string value for applicationid in the URL to confirm that the management screen is unique. Keep this in mind when saving links or bookmarks in case new profile service applications are created or deleted (Figure 14-20).

Inside the Manage Profile Service page, click Configure Synchronization Connections inside the Synchronization section. The connections page will list all current connections. Click Create New Connection to create a new connection for the User Profile Sync Service. The following screen will ask for information regarding the connection source (Figure 14-21). After selecting the connection type, account name, and password click the Populate Containers button. It is not necessary to click the entire domain; just select the organizational units that are needed (Figure 14-22). After clicking OK, the connection will be saved and viewable on the connection list. Navigate back to Manage Profile Service and click Start Profile Synchronization in the Synchronization section.

![](img/39df14430831d855c0b5afca90612649_390_0.png)

![](img/39df14430831d855c0b5afca90612649_390_1.png)

![](img/39df14430831d855c0b5afca90612649_391_0.png)

FIGURE 14-22

Do enough research on this topic with the SharePoint community, and it will be clear that the consensus regarding this process is to have a high level of patience. Luckily, you have two different ways to view the progress of synchronization. In the Profile Synchronization Settings located toward the right-hand side of the Manage Profile Service page, a Profile Synchronization Settings hyperlink will appear. Clicking the link brings up another browser window with updates regarding additions, updates, successes, and failures. This approach can be somewhat slow. The other option involves opening Forefront Identity Manager. Forefront Identity Manager is located at C:\Program Files\Microsoft Office Server\14.0\Synchronization Service\UIShell\miisclient.exe. FIM seems to be quicker in regard to displaying updates. Attempting to run FIM before having the synchronization service configured will display an error (Figure 14-23).

![](img/39df14430831d855c0b5afca90612649_391_1.png)

FIGURE 14-23

> For more information regarding Forefront Identity Manager and the role that it plays with the User Profile Synchronization Service, visit “Rational Guide to Implementing SharePoint Server 2010 User Profile Synchronization” by Spencer Harbar. The following link is probably the most important resource right now in regard to User Profile Synchronization: http://www.harbar.net/articles/sp2010ups.aspx.

## Managing Profiles

After successfully synching to Active Directory or a user profile source, statistics regarding the number of profiles and properties collected will appear in the Profiles section on the Manage Profile Service page (Figure 14-24). To manage individual profiles, click Manage User Profiles. By default, none of the profiles will be displayed when first visiting this page. Start out by typing in the last name of a user or entering the first letter of a name; SharePoint will then display a list of matching results. On an individual basis, it's possible to edit a user's properties and My Site.

| Profiles | User Profiles | 12 |
|---|---|---|
| Number of User Properties | | 60 |
| Number of Subscription Properties | | 1 |
| Number of Organization Properties | | 1 |

FIGURE 14-24

By selecting Manage Personal Site Settings, the administrator will be redirected to the user's My Site Settings page. As administrator, you can alter features, permissions, or content just as with any regular SharePoint site. When visiting other profile My Site personal sites as administrator, remember that the site is associated with the user but the navigation area (My Site, My Newsfeed, My Content, and My Profile) is attached to the administrator (or whatever account is currently being used). Multiple-item select is once again available on this list. However, in this example multiple select only allows the administrator to delete.

Because a My Site is considered a site collection, it can be configured much the same as other SharePoint sites. A My Site can also be configured for site confirmation and deletion (Figure 14-25). SharePoint can be configured to detect unused sites so that administrators can manually alter or delete these sites. SharePoint can also automatically delete the unused sites as well. This functionality depends on configuring outgoing e-mail settings. For more information, see “Manage Unused Web Sites (SharePoint Server 2010)” at http://technet.microsoft.com/en-us/library/cc262420.aspx.

![](img/39df14430831d855c0b5afca90612649_392_0.png)

FIGURE 14-25

## Configure People Search

After configuring the User Profile Service, not only will My Site personal sites be functional but so will People Search. This means that the search service (assuming it has been configured) should be able to crawl the profile store. If People Search is not working in your farm, you have two configuration items to double-check. Navigate to the Search Administration site for the Search Service application.

To visit the search administration page, navigate to Application Management inside Central Administration. In the Service Applications section, click Manage Service Applications. This should be another link to include in the Resources link library.

In the Crawling section, click Content Sources (Figure 14-26) to verify which sites are being crawled. This property page will verify that the crawler is looking at the User Profile Store. Depending on the farm, numerous content sources could be listed. In most cases, there will be one entry in this list entitled Local SharePoint sites. Click Local SharePoint sites to view which start addresses are included (Figure 14-27). Verify that sps3://inserthostnamehere exists as a start address. For example, if the main application is http://contoso.com, the entry will be sps3://contoso.

- Crawling
- Content Sources
- Crawl Rules
- Crawl Log
- Server Name Mappings
- Host Distribution Rules
- Rules for Mime Types
- Index Reset
- Crawler Impact Rules

FIGURE 14-26

![](img/39df14430831d855c0b5afca90612649_393_0.png)

FIGURE 14-27

Once you have confirmed that the crawler has been configured to look at the User Profile Store, the next step will be verifying that the crawler has permission to enter the User Profile Store. Navigate back to Manage Service Applications on Application Management. Highlight User Profile Service Service Application and click Administrators in the navigation ribbon (Figure 14-28). Verify that whatever account is currently being used for the crawler has access to Retrieve People Data for Search Crawlers. Lastly, verify that a full crawl has actually been conducted in the farm. After a complete full crawl, inspect the Crawl History in the Search Administration page. Click the content source to view more details on the log. Verify the number of errors and top-level errors. Click Error Message to view the exact errors. Use the Host drop-down list to filter the errors to determine the exact root of the error. For more information, see “Post-Installation Steps for Search (SharePoint Server 2010)” at http://technet.microsoft.com/en-us/library/ee808863.aspx.

![](img/39df14430831d855c0b5afca90612649_393_1.png)

FIGURE 14-28

## Planning for Large-Scale My Site Deployments

Earlier in this chapter, a solution regarding planning content databases — based on the number of users inside a corporation — was discussed. Managing content databases is just one aspect of planning for a large user base for My Site usage. The other side of the coin is ensuring that the SharePoint farm can handle the network load behind social computing. Discussions regarding scaling a SharePoint farm could easily fill an entire book. This section briefly describes options for planning and monitoring performance inside your SharePoint 2010 farm.

Performance is dictated by how efficiently SharePoint handles requests per second. RPS extends further than just page loads. A single page could include several requests to the server. Social computing adds even more requests to the stack:

- Users creating keyword tags, ratings, and notes
- Generating data for activity feed listviews
- User-generated profile property updates
- Storing and displaying My Site status updates
- Tagging activities that trigger security trimming
- Traffic generated by the Outlook Social Connector
- Incremental and full crawls to detect social data updates/changes

Microsoft has released a white paper that discusses social computing capacity planning for SharePoint 2010. The white paper outlines the effect of scaling a SharePoint farm to accommodate increased RPS. Microsoft lists in detail what to expect when adding multiple web front-ends or application servers to the farm. It also helps predict when and where bottlenecks might occur. For example, if a client is rolling out the Outlook Social Connector to 100,000 users, the administrator must use three front-end web servers to support the traffic. For more information, see “SharePoint Server 2010 Performance and Capacity Test Results and Recommendations” at http://www.microsoft.com/downloads/details.aspx?FamilyId=Df61eac86-ad47-4865-9378-80040d08ac55&displaylang=en.

It's possible to monitor an existing SharePoint farm with System Center Operations Manager 2007 (SCOM 2007). Installing the SharePoint 2010 Products Management pack will enable administrators to collect SharePoint-specific performance counters. As opposed to manually searching for issues, SCOM 2007 will send out e-mail alerts based on custom rules or events related to outages and performance monitoring. You can find an article on “Microsoft SharePoint 2010 Products Management Pack for System Center Operations Manager 2007” at http://www.microsoft.com/downloads/details.aspx?FamilyId=5c73415d-97ba-4dbc-8e92-2cde4a507f91&displaylang=en.

## Manage User Properties

The process of mapping Active Directory properties to the User Profile Store is generally handled automatically. However, it is possible to deviate from default behavior and present AD data differently inside SharePoint. To edit individual user properties, go to the Manage Profile Service and click Manage User Properties in the People section. Navigate to a property and select Edit. The following screen will show numerous property values. From here it is possible to hide attributes in the Policy Settings and Display Settings. Administrators can also mark properties as read-only in the Edit Settings section.
