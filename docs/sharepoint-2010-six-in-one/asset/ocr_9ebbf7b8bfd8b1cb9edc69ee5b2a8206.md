however, the Profile pages also play a key role in search, so care should be taken when customizing the pages. One other item of note is that when you create a Profile page, a new BCS action is created for the ECT called View Profile, which links to the Profile page.

# Search

One of the most powerful features of the BCS is the ability to surface line-of-business data in enterprise search results. Administrators can create content sources that will index external data as shown in Figure 10-8. Once a crawl has run, the items in your external system will be visible in search results pages.

![](bbox=[0.123, 0.316, 0.792, 0.497])

# FIGURE 10-8

Figure 10-9 shows a sample of search results for business data items. The links for items returned in the search results point to the Profile page that was created for the entity. Both the Profile page and the Search Results page can be customized to provide a richer user experience; however, the out-of-the-box experience surfaces your external data in search results with very little effort and is often an easy win for SharePoint deployments.

![](bbox=[0.506, 0.556, 0.926, 0.753])

# FIGURE 10-9

# BCS Actions

BCS actions allow you to interact with your external data. BCS actions are parameterized URLs that are dynamically populated with business data before the links are displayed to end users. Each entity can have multiple actions defined as well as a default action, which is typically a link to view the Profile page for the item.

An example of a URL that can be parameterized is a link to Bing Maps:

```
http://www.bing.com/maps/?v=2&where1=Seattle,WA
```