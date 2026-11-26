
## SUMMARY

That brings us to the end of this workflow section of the book. I hope you’ve enjoyed your journey and have found the information in it to be useful. In this chapter you have learned about the new ability in SharePoint 2010 to import reusable workflow that was built with SharePoint Designer. You’ve also learned about the different pros and cons of taking this approach as well as different items to be aware of. You also learned about an approach to some workflow-like functionality through the use of event receivers and how those can play a role in your overall workflow strategy. Next you learned about the ability to create your own custom activities/actions for use inside SharePoint Designer. Lastly, you were able to see how you can create a custom workflow inside Visual Studio 2010 using Workflow Foundation. Workflow Foundation is at the core of all the workflows you build using Visual Studio and at some level all workflows that are hosted in SharePoint.

## PART VII

## Enterprise Search

- CHAPTER 18: Introduction to Enterprise Search
- CHAPTER 19: Administering and Customizing
- CHAPTER 20: Fast Search
- CHAPTER 21: Wrapping It All Up

## Introduction to Enterprise Search

### WHAT'S IN THIS CHAPTER?

- Understanding why search is more important and more complicated today
- A survey of SharePoint 2010 search product offerings and how to choose the right one for you
- A look at the search user experience, how to utilize it, and what information it provides to end users

Search has become a powerful and ubiquitous tool in business enterprises and personal life. Very few users in an enterprise have not had some experience with a search engine in one form or another. Search engines help us find such things as pictures of tree frogs, websites that sell office chairs, and the latest car-chase videos. They also help us answer questions like: Where do tree frogs live? How is the traffic on the Eisenhower? What is today's horoscope?

In short, search connects people to data that is timely and relevant to their current needs. In today's enterprises, the data is located on multiple systems that may or may not be under the control of the organization. Relevant data on those systems is in an increasingly abundant number of data formats. The corpus of content that our organizations are interested in is so large that end users can no longer simply browse for files or remember where all their documents are. In today's enterprise, search is becoming a business-critical system.

The SharePoint 2010 stack of search products offers search solutions that address nearly every search need that an organization may have, from the small-scale team and small business search all the way up to worldwide enterprises. With this broad range of search coverage and the depth of features offered by SharePoint comes a complex set of technical and conceptual components. You cannot simply “turn on” search and expect it to work. An effective search solution requires a lot of analysis and a lot of up-front configuration. Once in place, it will require constant monitoring and tweaking so that it does not grow stale and useless over time.

This chapter focuses on getting you up to speed with search and the SharePoint search products. It does not include any technical directions for configuring search components; that is saved for Chapters 19 and 20. Rather than jump into the technical side, this chapter introduces you to each of the moving parts involved in a search engine. Then it covers each of the SharePoint products that provide search capabilities. Finally, the chapter wraps up with a user's guide point-of-view discussion of the search user interface.

### UNDERSTANDING SEARCH

When you come to a search product for the first time, it's important to understand how a search engine works. How do people use a search engine? What results do search users expect to see? How does the search engine gather results and present them to the end user? How much can I change the user interface to meet my organization's unique style and needs?

Often we think of search as a simple query/response model where the end user types in a set of keywords and the search engine displays results in a series of pages. Search Engine Optimization experts leverage this model to help get targeted entries higher in the search results page. The error in this model is that it does not take into account all the things a search engine can accomplish, nor does it allow for the variety of ways in which a person uses a search engine. This section begins with a discussion about search behaviors — a cursory look at how people use search engines and the kinds of results they expect to see. (Spoiler alert: People do more than search for a specific website.) The section then explains the many working parts that make up the search engine system — you cannot learn how to select and configure search until you first know how it works and how to use it.

### Search Behaviors

Users approach search engines in a variety of ways and for a variety of purposes. The user who has forgotten where he uploaded a sales report uses search to find his document. The user who is writing a statement of work for the very first time uses search to find a set of sample documents to help him get going. The marketing manager who is getting ready to launch a product line will use search to find all content related to the product. The human resources specialist will use search to locate areas of expertise in the organization. In short, every user interacts with the search system in his or her own way and brings individual problems to the search. To be able to design and operate an effective search solution, it is helpful to distill these search behaviors into a few broad categories that the search manager can understand and manage.

- Content search: SharePoint is optimized for the content search approach. In a content search, the user searches to find results that are related to a specific keyword or phrase. The search user is looking for a specific piece of content and may not know where it is located or may have forgotten. Content search answers a question like “Where is this year’s benefits summary?” or “Where is the sales presentation that I uploaded yesterday?” It can also answer location-type questions like “Where is the Acme project team site?” or “Where are the corporate logos?”

- Query search: Sometimes we don't need a specific piece of content as much as we need to answer a question about a topic. In the query search approach the results are a collection of content and locations related to the search term in some way. This allows the search user to browse through a small set in a single location (the search results page) rather than haphazardly going through sites, file shares, databases, and other systems to answer the question. Some questions answered by the query search approach are “What do other statements of work documents look like?” or “Who’s contributing the most documents on network operations?”

- Research search: Research search is a refinement of query search but is directed more to providing all information relative to a topic. More than answering a single question, the end user expects to browse and aggregate the information returned by the search engine. Perhaps the user is writing a report in response to an audit or is contributing to the company’s annual report. In these and similar cases, the user may want to see people results that show most frequent contributors, a complete listing of all team and project sites related to the topic, presentations, reports, and other information that the searcher can then use to complete the audit report or annual report.

- Application search: Application search is a special situation used by developers who are building custom solutions. Many times, a developer may build an application that uses the search engine to provide data to the application. For example, a developer may build a Web Part that uses search against the company’s CRM solution to display client information that is specific to the logged-in user.

In most organizations, you’ll find all these search behaviors; some will be used more frequently than others. It is important to understand these categories of search behavior and how they are used in your organization, because each edition of SharePoint search products offers features that are optimized for each of these scenarios. This will not only affect your selection of a search product; it will also affect the operational maintenance and monitoring of your search solution. Knowing these behaviors will directly affect the success of your search solution.

I once consulted on a search project for a major food corporation where a senior vice president was counseling to scrap the current search solution and bring in a new one, because he thought the current solution couldn’t deliver relevant results. The problem was that this particular person frequently uploaded documents to team sites and promptly forgot where they were, or he had someone else upload documents and did not get a document link from them. When he came back to the system on the same day or within a couple of days he would search for the documents by entering the document’s filename in the search box — a technique that should put the desired document at the top of the list. Consistently, the documents would not appear in the search results — not just the first page, but not at all. When we examined his behavior against the search system, we found that the implementers of the search solution did not consider a user behavior in which the user would use search to find documents within a few days of uploading them. They assumed there would be a larger lag between uploading and searching and therefore set the crawl schedules at one-week intervals. When we changed the crawl schedule to every four hours, the VP began to find his documents every time he searched. Ultimately the problem was not the technology; it was the operational understanding of user behaviors.
