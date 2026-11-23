# Design a basic search engine Caching

Given a search engine database implementation which supports QuerySearch() function which will return the best list of URLs based on the words of the query. This time you need to design the web server implementation of this such that there are N number of the web servers that are responding to the user queries. Any web server can be picked at random. QuerySearch() is a heavy operation so you need to design, caching for this system so that database access is reduced.

# Use Case

+   1. The user of the system will provide query string and system will respond with the proper list of URLs corresponding to his request.
+   2. Given that, the database operations are very heavy we need to minimize them by caching the queries at the web server.
+   3. We need to keep the frequent queries in the cache and stale queries need to be removed from the cache.
+   4. We need to have some proper refresh mechanism for each query.

# Basic Design

Let us lust forget about an N number of machines and assume that QuerySearch() operation happens on a single machine. Now we would like to cache queries. Each query will consist of some string. In addition, the result of a query is a list of URLs.

We need to have a quick cache lookup so that we can get the result of the Query from the cache if it is present there. Also, need to have some proper refresh mechanism for each query.

The Hash-Table is most effective to keep the cache. By using a hash, a table lookup is fast. However, if the cache is filled how you would remove the least used data from the cache.

A linked list can be used to remove the old data. You can keep a double linked list to manage the old data removal. Whenever a data is accessed, it