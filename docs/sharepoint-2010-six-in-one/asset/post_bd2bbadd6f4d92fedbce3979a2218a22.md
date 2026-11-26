
When searching for terms, the same suggestions drop-down that is used while tagging will appear under your search item. By clicking the suggestion, the properties area will refresh with new attributes. In this area, the system gives the option to specify whether or not the term should be available for tagging. This option hides the term from being selected again by other users but does not delete the term. To delete a term, hover over the item in the tree navigation to bring up another contextual menu (Figure 13-17) with the options of either Move Keyword or Delete Keyword.

![](img/39df14430831d855c0b5afca90612649_368_0.png)

If you do not see any of these items or if the checkbox for Available for Tagging is grayed out, you have more troubleshooting to handle. In the left-hand navigation, select Managed Metadata Service. Inspect your Term Store Administrators (Figure 13-18). If this item is blank, then you've located the reason why you aren't able to delete terms.

![](img/39df14430831d855c0b5afca90612649_368_1.png)

Term Sets have the following attributes (Figure 13-19):

- Term Set name, description, and owner: These attributes provide a short overview of the Term Set and displays who the owner is.
- Stakeholders: These are people who need to be notified before making changes to the Term Set.
- Submission Policy: This attribute opens the Term Set to contributions from users besides the metadata managers.
- Available for Tagging: With this attribute checked, it allows users to use this Term Set for tagging. If this is not checked, then users will not be able to see this Term Set in the Suggestions drop-down menu from the tagging pop-up window.

Once tags are placed into the Managed Metadata Service, it is possible to organize and move these tags or terms around. Terms inside the keywords Term Set can be only deleted or moved. Items that exist in other Term Stores have numerous other functions. Term Sets also have different functions available to them.

### FIGURE 13-19

## Term Sets

Term Sets have the following functionality:

- Copy Term Set: When copying a Term Set, a pop-up box will appear indicating that the terms inside the Term Set will be copied over to the new Term Set (Figure 13-20).

SharePoint 2010 will call the term "Term Set, copy of xxx". When you click a term in the new Term Set, SharePoint will show that the term is a member of multiple Term Sets now and which set is the source.

- Reuse Terms: A modal pop-up (Figure 13-21) will ask the user to select a term from another Term Set. After clicking OK, SharePoint will then copy that term into the current Term Set. When viewing the properties of the term, multiple Term Sets will appear with the original Term Set being the source.

![](img/39df14430831d855c0b5afca90612649_369_1.png)

### FIGURE 13-20

### FIGURE 13-21

- Move Term Set: The Move Term Set action allows the user to move a Term Set from one group to another or change the home of the Term Set to another site collection.

- Delete Term Set: Deleting a Term Set just deletes the container that holds all the terms. SharePoint will then move these terms into a Term Set titled Orphaned Terms. It is the administrator's responsibility to then move these items to a new Term Set (Figure 13-22).

## Terms

Items in Term Sets can be copied, reused, merged, deprecated, moved, and deleted. Selecting a term to merge to another places the originally selected term as a synonym to the second term (Figure 13-23).

![](img/39df14430831d855c0b5afca90612649_370_1.png)

### FIGURE 13-22

![](img/39df14430831d855c0b5afca90612649_370_2.png)

### FIGURE 13-23

If a term was copied from another Term Set or is not a source term, the merge-term option will not be available.

When deprecating a term, the term will remain in the Term Store but will no longer be available for tagging.

It is also possible to import terms into SharePoint 2010 Managed Metadata by loading a comma-separated values file. Limitations to this process exist, such as requiring each file to have at least one Term Set. The import process also supports nesting up to seven levels deep. This import process is another option to get terms into Managed Metadata without allowing access into the Central Administration application. To make this process even easier, Victor Wilén wrote a template in Excel 2010 to create Term Stores that manage the following properties:

- Term Set name
- Term Set description
- LCID
- Available for tagging
- Term description

For more information on the Excel 2010 template from Victor Wilén, visit the following link: http://www.victorwilen.se/Post/Create-SharePoint-2010-Managed-Metadata-with-Excel-2010.aspx.

SharePoint 2010 also provides a mechanism to support multilingual Term Sets (Figure 13-24). After installing the appropriate language packs, go inside the Managed Metadata Service to set the default language and then add the working languages.

![](img/39df14430831d855c0b5afca90612649_371_0.png)

For more information regarding this, visit Multilingual Terms Sets (SharePoint Server 2010) at http://technet.microsoft.com/en-us/library/ff678224.aspx.

## ADVANCED RATINGS TOPICS

While working with the beta version of SharePoint 2010, I found that the ratings service can be troublesome at times. The RTM release has proven to be extremely stable compared to previous releases. If the Ratings feature is not available as an option to be enabled in a document library, the following section walks you through the steps to enable the ratings service in a SharePoint farm. Another section reviews the concept of bubbling up content to users by looking at popular items.

### Troubleshooting Ratings Service

If you don't have the Rating Settings link and have confirmed that the User Profile Service is running, I have a few troubleshooting steps that may help out. The PowerShell command is as follows:

```
enable-spfeature <insert featureid here> -url <insert url here>
```

Getting the URL is easy but the featureid will take a few more steps. Navigate to the following directory on your SharePoint server:

```
~\Program Files\Common Files\Microsoft Shared\Web Server Extensions\14\template\features\
```

Inside Features, find the Ratings folder, then open the feature.xml file. The feature ID is located toward the top of the xml file (Figure 13-25). The entire GUID (without the parentheses) is needed for the PowerShell command.

![](img/39df14430831d855c0b5afca90612649_372_0.png)

### FIGURE 13-25

After running the PowerShell command, the Ratings Settings link should be visible for your document library.

### Filtering Content Based on Ratings

By now I hope you have the ratings service up and running with hundreds of users' rating documents. Items that are highly rated certainly should raise awareness of their content. But unless you have a strategy of letting your users know where this content is, chances will be high that it will be disregarded. In this section you learn how to filter content based on ratings and highlight this content to your users.

When ratings are enabled on your document library or list, the ratings will appear as a column. Essentially, ratings are no different from any column that contains data. Because ratings can be viewed as columns, SharePoint 2010 gives us options for viewing, sorting, and filtering data based on ratings. For your larger document libraries or lists, it's possible to create views based on sorting the Ratings field. It is also possible to hook into the Ratings field using a Content Query Web Part.

Creating views in SharePoint 2010 is essentially the same process as in 2007. Assuming that you have permissions to create views, you should navigate to your document library and select the Library tag in the Library Tools section of the Ribbon. The Create View button will be visible toward the left-hand side of the Ribbon (Figure 13-26).

![](img/39df14430831d855c0b5afca90612649_373_0.png)

On the Choose A View Format splash screen, select Standard View. Give your view a new name and scroll down to the Sort section. In this area, you can sort the items in your document library by rating. In case you want to omit entries that are not highly rated, notice that the same column can be used in the Filter section (Figure 13-27).

![](img/39df14430831d855c0b5afca90612649_373_1.png)

SharePoint 2010 provides another column related to ratings called Number of Ratings. This inclusion can become quite powerful. As you create your views, filter on content that is rated higher than 4, and then sort by number of ratings. This will give your users content that is not only highly rated but also extremely popular.

Setting up views to expose popular, high-rated information will certainly assist your user base. However, the downside of using views is that they are limited to only one content base. Using the Content Query Web Part pulls in content from a variety of sources in your site using the same type of logic used when creating views. Navigate to any page and click the Edit Page button in the Ribbon. Depending on the page layout you're using, you will see Add a Web Part in various places on your page. Clicking that link brings up a Web Part menu directly beneath the Ribbon with three sections: Categories, Web Parts, and About the Web Part. In the Categories section (Figure 13-28), select Content Rollup, then click Content Query in the Web Parts area.

![](img/39df14430831d855c0b5afca90612649_373_2.png)

Pick the Web Part zone that you want the Content Query Web Part to be added to and click the Add button. The Web Part will be added to the top of the Web Part zone titled Content Query. Hover over Content Query to expose another menu displaying the options to minimize, close, delete, or edit the Web Part. By selecting Edit, another menu with the properties for the Content Query Web Part will appear on your screen. From here you can alter the title of the Web Part to something more relevant. More importantly, it's possible to edit exactly what data can be pulled into this Web Part. The first property in the Query section concerns displaying items from either all the sites, an individual site and its subsites, or a specific list. What you select will impact the next area that you have to alter, which is Additional Filters (Figure 13-29).

![](img/39df14430831d855c0b5afca90612649_373_3.png)
