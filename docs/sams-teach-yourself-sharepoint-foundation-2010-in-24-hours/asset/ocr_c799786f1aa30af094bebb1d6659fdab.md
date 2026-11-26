![](bbox=[0.19, 0.11, 0.73, 0.39])

Next, we look at how to do searches using the data we will have indexed in the crawling/indexing phases.

# Using the Search Server 2010 Search Function in the SPF 2010 Site

Here it seems logical to do our search from the newly created Search page—which is the default page of the new site we created in Hour 13, “Using SPF 2010 Search and Installing Search Server 2010 Express,” (see Figure 13.16). When we go to that page, we see a simple entry form for searches.

Entering a search term there gives us a different (and probably slightly better) search than we would get from the standard SPF 2010 search. However, it’s messy to always need to go to this page when we already have search boxes in our existing sites, so let’s consider what happens if we search in the default site that SPF 2010 created.

What actually happens is that, unlike the situation with the v3 products where you had to fiddle with the system to get this to work, the Search in the default SPF 2010 site by default will use the Search Server 2010 search function.

You can check this (or turn it off if you want to keep the two kinds of searches strictly separated) with the following steps:

+   1. Go to Central Administration.
+   2. Select Manage Web Applications.