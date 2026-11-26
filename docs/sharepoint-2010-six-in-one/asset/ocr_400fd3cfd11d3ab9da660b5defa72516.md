+   > Content can go through an approval process before it appears “live” on a website.
+   > Content can be scheduled to appear or disappear from a website at a given point in time.
+   > Content is often stored in a database rather than in files on a filesystem.

Many WCM solutions are available for free on the Web. Many of the free blogging sites available online provide a WCM solution for their users. Blogger.com, for instance, allows non-technical users to post content, including text and graphics, to their own websites. Blogger.com users can decide how they want their sites to look by choosing from available templates. Blog authors can choose to save draft versions of their postings, preventing that content from appearing on the site until they choose to explicitly “publish” the content. Additionally, many of the social media sites (like MySpace and Facebook), though not traditional WCM solutions, do allow non-technical users to upload their own content, content that is stored in a back-end database rather than on files on a filesystem. The wide adoption of WCM solutions on the Internet in recent years is an indication of its usefulness in both private and public spheres.

SharePoint Server 2010 provides WCM capabilities that can help small, medium, and large businesses and organizations publish content on their own websites. This chapter reviews the basic functionality provided in SharePoint Server 2010, and reviews how you can create your own page templates using Visual Studio 2010 and SharePoint Designer 2010.

# UNDERSTANDING THE PUBLISHING PROCESS

This section helps you understand the process of getting content into SharePoint and making that content available on a website for other users to view.

# Planning

Before you start the process of creating and managing your content, it’s important to do a little leg work. This section walks you through some basics of SharePoint WCM sites, answering some of your questions such as, “What is a publishing site?” and explaining which lists and libraries are included in a publishing site.

# What Is a Publishing Site?

Sites that use SharePoint’s WCM features utilize a publishing process, so they are frequently referred to as _publishing sites_ (a term that is used for the remainder of the chapter).

As you have probably discovered by now, SharePoint has a broad range of capabilities, such as allowing users to collaborate with each other, network with one another, or interact with external data. As was mentioned at the beginning of this chapter, the WCM features of SharePoint focus primarily on the ability to create attractive web pages, filled with textual content and images, which can be maintained easily by a non-technical staff of content authors.

SharePoint is a web-based application, so end users interact with SharePoint almost exclusively by using their web browsers. That being the case, _every_ page in SharePoint that a user interacts with via the browser is a web page, whether the user is using a publishing site or not. So what differentiates a publishing site from any other SharePoint site, and what makes a publishing page different from any other page?