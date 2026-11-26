When deciding between SharePoint Server 2010 and FAST Search Server 2010 for SharePoint, the key considerations will be how many users and locations you need to service. Both products are highly scalable in all three installation scenarios; however, extremely large organizations will benefit from many of the high-end performance and scalability features of FAST.

# Content Analysis

Though content and user location is an important first step in your product decision, it is not the only step. The amount of content, the types of content, and the growth rate of content will also factor in deciding which search product can service your needs. Thus, it is necessary to dig a little deeper into each content location to identify some important characteristics.

In the content analysis phase, you will want to go beyond the storage medium, such as database, file share, or web, and look at the files and types of the content located in each of those systems that the crawler must index (Table 18-2). The total set of files and the amount of space they consume is known as your search corpus. When managing a search solution it will be important to understand your corpus at all times as it grows. Understanding the growth rate of content in each location will also help you to configure and maintain a search configuration that will continue to be responsive as the system matures.

# TABLE 18-2: Search Content Analysis Worksheet

| CONTENT | TYPE | FILE TYPES | NUMBER OF FILES | SIZE OF CONTENT |
|---|---|---|---|---|
| SAP | Line of business | | | |
| R&D team sites | SharePoint | Lists, document libraries, pages | 2,000 | |
| R&D shared drives | File shares | Word, Excel, PDF | 10,000 | 2 GB |
| Engineering shared drives | File shares | Word, PDF, CAD | 5,500 | 8 GB |
| Engineering project database | SQL Server | | | |
| Corporate website | Web | Pages, video, images | 450 | 500 MB |

The first metric to keep in mind is that each Search Server product has a finite number of items that it can index. Your content audit should give you a very close idea of the size of your current corpus, which will be your starting point for a search solution; but, it is only the starting point. As time passes, the size of your corpus will change as business users create and remove files in each of your content locations. You will need to make sure that your search solution will be able to grow with the corpus over time. Table 18-3 summarizes the limitations of each search product.