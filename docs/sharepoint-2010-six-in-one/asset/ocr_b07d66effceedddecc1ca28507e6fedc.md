applications for FAST content and FAST query. There is a great deal of consistency between the layout and pages of the search service application and the FAST service applications. It is essential that you learn the content of this chapter before moving on to the more advanced world of FAST.

![](bbox=[0.645, 0.102, 0.875, 0.188])

The left navigation of the search service application is divided into four major sections that represent the four major administration activities you will perform with search: Administration, Crawling, Queries, and Results/Reports. The Administration section provides farm-level and search service application-level settings for your search installation. Under normal circumstances you will configure these settings during the installation of search, and you will revisit them only when making major topological changes to your search infrastructure, such as scaling out servers.

# Search Administration

The Base Search Administration page (Figure 19-2) that appears when you open the search service application provides statistical information about your search installation, a crawl history, topological information, and shortcut links to common search administration activities that you will perform. For the most part, you will use this page as a quick sanity check to see how things are going in your search application. You will also use this page if you ever need to change the default content access account. This is the account that the crawler will use to read content at all content sources when no other credentials have been provided through crawl rules.

| System Status | |
|---|---|
| Crawl status | Online for crawling |
| Background activity | None |
| Recrawlable items | 1,000 items per second |
| Searchable items | 1,218 |
| Recent query rate | 0.00 queries per minute |
| Propagation status | Idle |
| Default content access account | CONTOSO\Administrator |
| Crawl e-mail address | crawladmin@contoso.com |
| Crawl rules | None |
| Scopes update status | Idle |
| Scopes update schedule | Automatically scheduled |
| Scopes needing update | 0 |
| Scrape alerts status | Off |
| Query logging | On - Enable On - Disable |

| Crawl History | | | | | |
|---|---|---|---|---|---|
| Content Source | Type | Start Time | End Time | Duration | Success |
| Local SharePoint sites | Full | 9/11/2010 11:14 AM | 9/11/2010 11:23 AM | 00:08:51 | 1,686 |

FIGURE 19-2