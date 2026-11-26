
- Deep results refinement: Similar to sorting results, SharePoint Server provides a limited set of facets that the user can select to refine a result set. FAST opens up the taxonomy to the refinement panel allowing you to configure any managed property as a refinement option.

- Similar results and result collapsing: When a user executes a search in the FAST Server Search Center, each result in the result set can include a link to show similar results, which will re-query the search engine with a request that is mapped to the individual search result. It also includes a link that allows the end user to collapse duplicates in the display.

## Architecture and Administration

FAST Search Server 2010 integrates closely with SharePoint Server 2010. Architecturally, it is composed of the same basic components described in earlier chapters: crawler, index, and query. In fact, most of the administrative pages and tools work in FAST exactly as they did in enterprise search. This is good news when your enterprise search solution grows to the point that you need to scale up to FAST. You’ll be able to leverage your knowledge of enterprise search to quickly put FAST into place, and you’ll be able to continue to run the enterprise search solution while you scale into the FAST solution. Figure 20-1 shows schematically how it all works.

Although FAST shares an architectural heritage with enterprise search, it expands on its basic components (Figure 20-1). The result is a hybrid of the two search systems that distinguishes between content searches and searches for people. In this hybrid system, People Search continues to be serviced by enterprise search, but all content searches are serviced by the FAST engine.

![](img/39df14430831d855c0b5afca90612649_553_0.png)

The hybrid approach to the search solution results in two search service applications for FAST: the FAST Content Search Service Application and the FAST Query Search Service Application.

The FAST Content Search Service Application handles all content crawling functions for the FAST server. FAST uses the same connectors that enterprise search uses to crawl and index content sources, and it includes additional connectors for high volume and Documentum searches. Like enterprise search the FAST Content SSA is able to crawl a variety of content sources.

The FAST Query Search Service Application handles all queries in the search system. It operates as a switchboard between content searches and People Search. If the query is for content, it passes the query to the FAST Search Server for processing. When the query is People Search, it passes the query to SharePoint Search.

## PowerShell

If you haven't already started to learn PowerShell, you will need to learn it to accomplish most meaningful tasks in FAST Search Server. PowerShell is a command line environment that gives Windows many of the shell and scripting capabilities that UNIX users have enjoyed for many years. With it, administrators are able to automate and accomplish more tasks in Windows with a single interface.

PowerShell is built on the .NET Framework, which allows the capabilities of the shell environment to be extended with .NET class-based commands and compiled assemblies. The compiled assemblies are added to PowerShell as snap-ins that provide the user with access to a set of commands defined within the assembly. These commands are known as cmdlets.

Both SharePoint Server and FAST Search Server install a PowerShell snap-in that provides search-specific cmdlets. These snap-ins are Microsoft.SharePoint.PowerShell and Microsoft.FASTSearch.PowerShell. As would be expected, the FAST-specific snap-in provides more cmdlets and a greater ability to configure search than does the SharePoint Server snap-in.

As stated earlier, a cmdlet is a class-based command that performs an action in PowerShell. Cmdlets are organized around a verb-noun command model in which the noun identifies the object and the verb identifies the action to be taken on the object. The most basic example of this is the verb Get and the noun Help which results in a cmdlet of Get-Help, which you can use to access the PowerShell documentation.

Due to the substantial number of cmdlets provided by both snap-ins, it is not practical to show them all here. I encourage you to take the time to read up on both the SharePoint Search cmdlets and the FAST cmdlets in their respective TechNet library entries. You can read about the SharePoint cmdlets at http://technet.microsoft.com/en-us/library/ee890087.aspx and the FAST cmdlets at http://technet.microsoft.com/en-us/library/ff393782.aspx.

## CRAWLING

Conceptually, the FAST Search Server crawler is no different than the SharePoint Server crawler. It is the portion of the search system responsible for accessing content at a defined content source and indexing the contents of each source item into the search index. Crawl parameters, crawl rules, and the other configuration options that were covered in the previous chapter apply and are used in the same way.

The key decision point between the FAST crawler and the SharePoint crawler lies in three specific capabilities: large-scale crawling, finding links in JavaScript, and advanced tuning. The FAST crawler is optimized for crawling and indexing large-scale content sources without any degradation in performance. Additionally, the crawler has the ability to follow links located within JavaScript code on a page — something that SharePoint Server cannot accomplish. Finally, you are able to configure nearly every aspect of the crawler.

Often, you'll scale up to FAST Search Server for one of these three reasons, not because you've maxed out the SharePoint Search Server. This tends to be true of FAST's other aspects as well; the need for advanced capabilities rather than simply growth will cause you to scale up.

## Tuning the Crawler

The FAST crawler can be configured with the FAST Content Search Service Application, using the same approaches and configuration pages as SharePoint Server. Within Central Administration, you create and edit content sources (Figure 20-2) that provide the crawler with basic instructions for accessing and indexing content. Similarly, you can create crawl rules, monitor crawl logs, and define file types in exactly the same way you learned in the previous chapter.

![](img/39df14430831d855c0b5afca90612649_555_0.png)

Leveraging the same configuration pages in Central Administration that you did for SharePoint Server makes the transition from SharePoint to FAST much easier and requires less of a learning curve. On the other hand, the configuration pages provided by Central Administration are substantially limited when compared to the vast array of configuration options available to the FAST crawler. Therefore, it is often in your best interest to abandon the Central Administration pages and get accustomed to working directly with the configuration files provided by FAST.

Advanced configuration is accomplished in FAST with a set of XML-based configuration files. These files are located within the etc folder of the FAST root folder on the search server (this is usually C:\FASTSEARCH\etc). You can conceptually think of these files as you would content sources in the search service application, with the exception that the configuration files give you greater control over how the crawler behaves.

As with content source definitions, you should have one configuration file per content source. Because the format of the file is XML, it is valid to include all your crawl information in a single file. But once you begin scripting your configuration into the Crawler Admin Utility or PowerShell, you will wish you had separated them into individual configuration files.

FAST Search Server installs three sample configuration files in the etc folder. When configuring your own advanced crawler, it is best to begin by copying one of these files and modifying it to meet your needs. The sample configurations include a simple, an advanced, and an RSS configuration. All three files include copious comments that provide you with more than enough information to understand what each setting does for the crawler.

## Crawler Administration Tool

FAST Search Server comes with a command line utility specifically designed to manage crawling in your farm. To use the Crawler Admin Utility you must be a member of the FASTSearchAdministrators group on the search server. The basic syntax for using the Crawler Admin Utility is crawleradmin <-switch>. Table 20-1 shows some of the more useful commands provided by the utility.

TABLE 20-1: Common Crawler Admin Utility Switches

| SWITCH | DESCRIPTION |
|---|---|
| -f | Adds a content source to the collection |
| -G | Outputs the configuration of the content source collection |
| -d | Deletes a content source from the collection |
| -s | Suspends a crawl |
| -r | Resumes a crawl |
| --quarantine | Blocks crawling for specified number of seconds |
