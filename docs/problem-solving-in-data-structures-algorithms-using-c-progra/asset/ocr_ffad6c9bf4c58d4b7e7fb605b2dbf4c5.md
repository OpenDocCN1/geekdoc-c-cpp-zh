# # YouTube
## Scenarios

+   1. Users have some profile according to which content is shown.
+   2. Content thumbnails are shown when the user opens the YouTube web page.
+   3. When the user clicks on some thumbnail, then that video is played on flash player.

# ## Constraints

+   1. Millions of users are going to use this service.
+   2. 200 million video requests served per day.
+   3. More reads than writes.

# ## Design

+   1. YouTube is supposed to serve huge number of videos for which it has video serving clusters. A single video can be served from multiple servers in clusters and from multiple clusters thereby distributing the disk read which increases the performance of the system.
+   2. The most popular videos are served from CDN. CDN is more close to the user, which reduce the response time. This also reduce the load to the video serving clusters.
+   3. The rest of the metadata of the video is served from other servers, as the user is not much interested in the metadata.
+   4. The rest of the application will be same, as it will have an application server, database servers, load balancer, caching etc.
+   5. There is more read than write so the master server topology will be used. Therefore, there can be a single master for writing and multiple slaves for reading.
+   6. Master data is replicated to slaves. Since slaves are same as master then the master is down, then slaves can be promoted to make as master.
+   7. Page to be displayed to the user depends on his subscribed pages, History etc.