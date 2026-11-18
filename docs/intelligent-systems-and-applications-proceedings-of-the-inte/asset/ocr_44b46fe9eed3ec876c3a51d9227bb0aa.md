# 4.3 Discussion

From testing result, bottle neck of this system seem to be from FUSE HDFS, test with one web server with MySQL database is just access to web directory and execute directly to database. In contract, every time user access to web content FUSE HDFS need to looking every relate to make web content in HDFS (include PHP converter library) can work. All of this factor make testing performance is slower, but our performance test is still show our system is possible to serve web content to client and NoSQL MongoDB database performance is already prove from many research that is faster than MySQL [12].

In the real situation, our simple system still show we can easy to expand our system to handle more user and provide an easy way to replicate web content and database. To improve performance, we think adding a cache layer might solve the problem.

# 5 Conclusions and Future Works

# 5.1 Conclusions

In this paper, From previous work, CDN based on Cloud storage called CCDN provide low cost, high scalability, high flexibility and high stability. Web content provider easily upload their contents to CCDN. Then CCDN Cloud storage will automatically Cloud Storage distributes the contents to slaves, guarantee the availability of contents for end users.

In this work, A Cloud Based Dynamic Content Delivery Network allow generating real-time web content by exploiting PHP and MongoDB, provide addition feature, high read-write performance, high availability, fault tolerance and high scalability from replication set NoSQL MongoDB database inside of CCDN architecture.

Our works create PHP connector from study differentiation of MySQL and MongoDB in many aspect, database scheme, compare syntax of both database operation. To provide simple step for user to migrate from MySQL database to use MongoDB in Cloud Based Dynamic Content Delivery Network, we develop tools – PHP MySQL converter and Database migration web interface.

# 5.2 Future Works

From current work, PHP converter is have only support simple CRUD operation to convert SQL syntax to MongoDB syntax. We want to support function like JOIN operation and DATE/TIME should be include.
For A Cloud Based Dynamic Content Delivery Network, we will add a cache to CCDN for caching web content from HDFS space to provide faster average access time. Cache the result to save PHP interpret time.