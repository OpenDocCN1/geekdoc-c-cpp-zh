For the purpose of this discussion, I will assume that your search decision will primarily fall between one of the enterprise products. The analyses presented here will also assist you if you are trying to decide between SharePoint Foundation (enhanced by Search Server 2010 Express) and full SharePoint Server.

# # Location Analysis

The first thing to consider when deciding your search solution, as well as when planning your selected solution, is to determine where the content and users are located geographically. In today's global environment content is often located not only in many different systems but also across the globe. In completing your analysis, you must consider both aspects of location.

The first aspect is to consider the system location of the content. That is to say, where are the physical files that your search solution will crawl and index? It is very rare to have a search solution where the entire body of content will lie within a single system. In most cases, content will reside in file shares, other websites, e-mail servers, remote and local databases, ERP systems, and other file repositories. In this step of your analysis you are less concerned with the kinds of content that you will search (that will be the focus of the next phase of analysis); rather, you need to understand where things are located geographically.

To develop a complete understanding of the content locations, it is most effective to develop an audit document or spreadsheet that will list all the content locations that contain files you want your search solution to service, as shown in Table 18-1. This spreadsheet should capture the kind or type of content location, such as database, e-mail, or file share, and it should capture the geographical location of the content.

TABLE 18-1: Search Content Location Analysis Worksheet

| CONTENT | TYPE | CONTENT LOCATION | USERS | USER LOCATION |
| :--- | :--- | :--- | :--- | :--- |
| SAP | Line of business | New York | All | New York, Chicago, Munich |
| R&D team sites | SharePoint | Chicago | R&D, Engineering | Chicago, Munich |
| R&D shared drives | File shares | Chicago | R&D | Chicago, New York |
| Engineering shared drives | File shares | Munich | Engineering | Munich |
| Engineering project database | SQL Server | Munich | Engineering | Munich |
| Corporate website | Web | New York | All | New York, Chicago, Munich |