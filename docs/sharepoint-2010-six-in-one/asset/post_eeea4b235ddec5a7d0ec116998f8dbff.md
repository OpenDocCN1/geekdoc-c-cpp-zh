
the text, offering terms that it's hoped are related (Figure 13-2).

The Suggestions drop-down supplements the items located in the Suggested Tags area. What other people are doing, whether it be tagging or making notes, will appear in the Recent Activity section. The Note Board tab in the same pop-up window allows users to add freestyle notes to that item. Clicking the I Like It button does not pop up another window, but it shows up as activity to others, which will, it’s hoped, put a spotlight on the item.

![](img/39df14430831d855c0b5afca90612649_360_0.png)

## What Can Be Tagged; What Are Notes?

It’s possible to tag any SharePoint page (even the pages in the Central Administration site) — basically anything that is housed on a page. Some examples:

- An entire web page
- SharePoint list
- Document library

During the tagging process, you might have noticed the ability to tag external content with a link. Right-click or drag and drop this link to your browser’s favorites or bookmarks toolbar to tag external sites. Adding the tagging link to your favorites or toolbar adds a button to your browser called Tags and Note Board. Now that this link has been added to your browser toolbar, it’s extremely easy to tag external items. Users just have to navigate to the external web page and click the Tags and Note Board shortcut in their browser. Doing this pulls up the same modal pop-up window with the option to add Tags or add items to the Note Board.

One reason tagging external content is important is that it adds additional knowledge to your company. For example, I found an excellent link that discusses SharePoint 2010 and wanted to share this with my teammates on the Microsoft SharePoint Team blog. All I had to do was visit the site and add some tags or notes to the item. My activity then appeared in all of my teammates’ newsfeeds, which is exactly what I wanted. The activity was also displayed to anyone visiting my profile under the Tags and Notes section.

![](img/39df14430831d855c0b5afca90612649_360_1.png)

In addition to adding metadata or tags to items, it’s possible to include notes on items. Unlike tagging, the interface will not display suggestions; however, SharePoint will show existing notes. These existing notes will not only be displayed on the modal pop-up (Figure 13-3) but also on the user’s profile page as well as under Tags and Notes.

## Visibility of Tags

It's possible to hide the visibility of tags on items. Tags can be marked as private, making them invisible to anyone else. During the tagging process, you'll see a checkbox labeled Private: Do Not Show My Tags on This Item to Others (Figure 13-4).

![](img/39df14430831d855c0b5afca90612649_361_0.png)

This will add the tags to the items and to your profile, but no one will be able to view them besides the Administrator.

You can also manage tags on your profile page. Under Your Profile, the Tags and Notes section will contain all the user's recent activity. Next to each tagging activity is a checkbox: Make Private. Either mark existing public tags as private or vice versa (Figure 13-5).

![](img/39df14430831d855c0b5afca90612649_361_1.png)

### What Does It Mean to ‘Like’ an Item?

It is possible to select multiple items and click the I Like It button to tag them. Navigate to any document library or list and select multiple items. This will highlight at least a few rows inside your list. Notice that as multiple items are selected buttons begin to be grayed out in the Ribbon. One of the buttons that is not selectable is the Tags & Notes button; however, I Like It is available (Figure 13-6).

![](img/39df14430831d855c0b5afca90612649_361_2.png)

Liking an item is a quick and easy way to broadcast to others that a certain content or item is valuable. This information will appear in your co-workers’ news feeds and on your personal page in SharePoint in the My Profile section under Tags and Notes.

### Discover How Tags Will be Suggested for Future Users

Once a tag is saved into SharePoint, that item will be suggested to others when they attempt to tag items. During the tagging process, as soon as SharePoint detects a similar word a suggestions area will appear.

Saved terms will also appear in everyone’s newsfeed on their personal sites. The newsfeed aggregates current activity and enables users to drill down to specific activity. This will expose the hottest terms being used at the current time. Typically it will be possible to see an influx of activity and discovering new projects or uncover the active users for a given project. SharePoint 2010 is a social platform; the newsfeed will spark more communication and add more exposure to what is being worked on inside the company (all without sending out a single e-mail or phone call).

Visiting another user’s personal page in SharePoint is yet another method of discovering existing tags. This allows others to uncover how one person may be tagging items.

## What Is the Tag Cloud Web Part?

A tag cloud is a list of words visually depicting user-generated tags and their frequency. The concept behind the cloud is simple: as more content is added and tagged to the site, the visual size of the tag will become larger.

The tag cloud Web Part is an out-of-the-box feature. Adding this to a SharePoint page will allow users to immediately see what type of content is in the site and what content is more prevalent than others. Users can also click a term in the tag cloud to filter data. By clicking a tag, the user is redirected to a tag profile page that displays all items that have been tagged with that term along with other actions related to the term.

This Web Part can be added to any SharePoint page depending on your permission level on the site. While editing the page, Tag Cloud will appear in the Navigation category (Figure 13-7).

![](img/39df14430831d855c0b5afca90612649_362_0.png)

A tag cloud has the common Web Part properties that can be edited: appearance/layout/advanced. The tag cloud's configuration will allow the Web Part to show tags that were created by just the current user or every tag that exists on the site. You can change the number of terms to be displayed in the Web Part and add the count next to each term as well. The Miscellaneous properties can be altered to show terms from one month, one year, or all dates.

## What Is the Tag Profile?

The Tag Profile web page is a landing area for an individual term. You get here by clicking a term or tag on the tag cloud Web Part. The Tag Profile page has four distinct areas: Title, Tagged Items, Get Connected, and Note Board (Figure 13-8).

![](img/39df14430831d855c0b5afca90612649_362_1.png)

When first navigating to this page, the Title area will display the tag name and which Term Store the term is located in. If SharePoint detects a similar tag that exists in another Term Store, it will display the term along with the Term Store.

The Tagged Items section displays all the items that have been tagged with the term that was selected. By default, SharePoint displays only the items that have been tagged in the past 60 days. However, it is possible to retrieve a list of all items. Near the bottom of the Tagged Items list is a link that will direct the user to search based on the tag.

> If you want to duplicate this behavior using SharePoint search, use the following format: socialtag:"tag"

The Get Connected section is tightly coupled to the My Site functionality of SharePoint 2010. From this page, you can add the tag to your profile responsibilities. As soon as you add the tag to your profile as a responsibility, it will appear on the My Profile page under Ask Me About. You can also add the tag to your newsfeed settings. After adding this term to your profile, it will appear in Interests under your Newsfeed Settings.

> The link to view people who follow the tag is simply a link to search using the following format: Responsibilities:"tag" OR Interests:"marketing"

Keep in mind that the search functionality is dependent on when the search crawler does its job. So if you just add the term as one of your own responsibilities you will have to wait for at least an incremental crawl to pick up on the update.

The Note Board section is located under Get Connected. This section contains freehand notes or comments regarding the tag in a list view. All comments or notes will be displayed here similarly to a message board. The purpose of the Note Board is to allow people to comment and share thoughts regarding the specific topic or term. For example, if the term is a product name, the product manager could enter a note indicating that the product is no longer available.

## CONFIGURATION AND ADMINISTRATION

A SharePoint installation will not have basic out-of-the-box functionality if the installation is not configured. Almost every SharePoint feature relies on a service that needs to be running and configured. These next sections walk you through the process of enabling tagging and ratings. Once the features are up and running, it is important to understand how to manage the tags or metadata that the SharePoint farm will start to collect from daily use.
