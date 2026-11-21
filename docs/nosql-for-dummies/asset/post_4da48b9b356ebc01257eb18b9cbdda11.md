
This reduces the cost of adopting NoSQL technology and allows you to “try before you buy.” This availability of open-source alternatives has caused commercial companies in the NoSQL space to offer free but well-featured versions of their software or to offer special startup licenses to small organizations.

## Easy to Scale

You don’t need to get a costly DBA to spend days refactoring SQL and creating materialized views in order to eke every inch of performance out of NoSQL systems.

Key-value stores can handle hundreds of thousands of operations per server. All types of NoSQL can scale horizontally across relatively cheap commodity servers. So, it’s much easier to scale your database cluster with NoSQL than with traditional relational databases.

In addition, because of their ability to scale, NoSQL databases also fit well into public and private clouds. NoSQL databases are designed to be flexible and expand and contract as the uses for your application change. This capability is often called elasticity.

## Eventual Consistency Data Model

Although I believe that mission-critical cases require ACID compliance, not every application needs to do so. Being able to relax consistency across very large clusters can be useful for some applications.

NoSQL databases allow you to relax these constraints or to mix and match strong consistency and weak consistency in the same database, for different record types.

## Esoteric Language Support

Pretty much all databases support the main programming languages such as Java and C# .NET. Many databases support the likes of PHP, Python, and Ruby on Rails.

NoSQL has a flourishing set of language drivers for an even wider range of programming languages. I’ve counted more than 34 different programming languages and platforms that are supported by NoSQL databases. If your organization has a domain-specific language, you may well find support for it in a NoSQL database.

## JavaScript End-to-End

JavaScript use has exploded in recent years. It’s a convenient scripting language both on the web and, thanks to Node.js, on the server-side.

Many NoSQL databases now support full end-to-end JavaScript development. This means your organization can now use the same pool of programming language skills to craft web applications and middle tier data APIs and business logic, as well as handle back-end database triggers and MapReduce-based analytical processing next to the data.

As a result, in comparison to other database technologies, the total cost of ownership (TCO) of NoSQL is lower.

## Index

### • A •

- ABAC (attribute-based access control), 82–84
- abstraction, 9
- acceptance testing, 92
- access control
  - attribute-based, 82–84
  - compartment security, 81–82
  - external authentication, 85–86
  - Identity and Access Management, 84–85
  - MarkLogic, 386–387
  - role-based, 80–81, 181
  - Single Sign-On, 85–86
- access groups, 159
- Accumulo
  - aggregating data, 162
  - block compression support, 150
  - Bloom filter support, 151
  - cell-level security, 182–183
  - history of NoSQL, 10
  - locality groups, 159
  - overview, 184–185
  - scalability, 164
- ACID (Atomicity, Consistent, Isolation, Durable)
  - Aerospike support, 122
  - ArangoDB support, 298
  - BASE versus, 45
  - Bigtables, 185–186
  - document stores, 219
  - for key-value stores, 99
  - Neo4j support, 306
  - NoSQL support, 17–18, 408
  - Oracle NoSQL and, 126
  - OrientDB support, 298
  - overview, 42–43
  - timeliness of index updates, 63
  - triple stores, 276–277
- ACORD (insurance policies), 60
- active anti-entropy, 129
- Active Directory, 86
- active-active clustering, 197–198
- advertisements, 112
- Aerospike
  - ACID support, 99
  - context-aware computing, 121–122
  - memory usage prioritization, 107
  - overview, 122–123
  - slack support, 119
- Affero General Public License (AGPL), 251
- aggregate databases, 36
- aggregate functions, 31, 50, 70
- aggregating data, 162
- AGPL (Affero General Public License), 251
- alerting capabilities, 70, 324–326, 339–340
- AllegroGraph
  - automatic indexing, 301
  - integrating graph store with document store, 281
  - integrating with Solr and MongoDB, 303–304
  - JavaScript scripting, 302
  - overview, 304
  - security, 302–303
  - SPIN API, 301–302
- Amazon
  - cataloguing similar to, 335–336
  - cloud environment from, 57–58
  - Dynamo paper, 10
  - founding of, 9
  - key-value stores and, 118
  - key-value stores, 252, 255
  - NoSQL support, 1
  - Riak history, 137
- amps, 245–246
- analytics
  - aggregating data, 162
  - with Cassandra, 195
  - for enterprise search, 331–333

### • B •

- AND Boolean logic, 320, 321
- Annotation Query Language (AQL), 298
- anti-patterns, 180
- AOF (append only file), 120
- Apache Cassandra. See Cassandra
- Apache Lucene. See Lucene
- Apache Spark, 69
- Apache Zookeeper, 343
- API for Enterprise search, 330–331
- append only file (AOF), 120
- AQL (Annotation Query Language), 298
- ArangoDB, 278, 296, 298
- article documents, 204
- assertions, 284
- Atomic, Consistent, Isolation, Durable. See ACID
- attribute-based access control (ABAC), 82–84
- austere clusters, 217
- authentication, 85–86, 387
- Autonomy (HP), 347, 348–349
- availability. See also HA
  - consistency and, 45–47
  - Dynamo paper, 10
  - enterprise application requirements, 19
  - key-value stores, 98–99
- Avro schemas
  - Oracle NoSQL support, 127
  - strong typing using, 102
  - Voldemort support, 124
- backward inferencing, 285–286
- BASE (Basically Available, Soft State, Eventual Consistency)
  - ACID versus, 45
  - defined, 42
- BaseX Technologies, 136–137
- batch processing
  - BigTable, 177–178
  - map/reduce, 54–55
- Berkeley DB, 125–126
- BI (business intelligence)
  - evaluating NoSQL options, 71
  - integrating technologies for, 53–54
- big data, 172
- Bigtable. See also Bigtable performance; Bigtable scalability; names of specific Bigtable clones
  - Accumulo, 183–184
  - active-active clustering, 154
  - adding feature in hybrid NoSQL database, 385–386
  - batch processing, 177–178
  - binary values in, 143
  - Bloom filters, 175–176
  - Cassandra, 190–191
  - cell-level security, 182–183
  - clusters, 145–146
  - column families, 142–143
  - columnar data type and, 31
  - compartment security, 181–182
  - consistency, 185–186
  - denormalizing data, 146–147, 175
  - document stores versus, 202–204
  - fast insertion of data, 189
  - general discussion, 141
  - Google paper on, 1, 8, 156–157
  - HBase, 179
  - HDFS with, 176–177
  - high availability, 157–158
  - history of, 171–172
  - Hypertable, 186–187
  - locking data, 148
  - map/reduce for, 177–178
  - partitions and, 144
  - replication, 156–158
  - reliability, 149, 190
  - role-based access control, 181
  - row keys, 142, 172–175
  - security, 180–181
  - sparse data in, 167–168
  - substituting key-value store with, 188–189
  - synchronizing clocks, 154–155
  - tablet servers, 148–149
  - timestamps in, 143
  - use cases, 167–170
- Bigtable performance
  - C++ versus Java, 184
  - caching data, 150
  - compression, 150
  - filtering data, 151
  - indexes, 184–185
- Bigtables scalability
  - aggregating data, 162
  - dynamic clusters, 163
  - indexing, 160–162
  - ingesting data in parallel, 159
  - in-memory caching, 159–160
- binary data, 143
- Binary JSON (BSON), 252
- bins, 32
- block compression, 150
- Bloom filters, 151, 172, 175–176
- Boolean logic, 318, 320, 321
- BPM (business process management), 222
- Brewer, Eric, 46
- BSON (Binary JSON), 252
- business evaluation for NoSQL
  - adding needed features, 75–76
  - cloud computing, 77
  - international considerations, 76–77
  - obtaining value, 73
  - open-source versus commercial, 74–75
  - skillset requirements, 73
  - support, 73–74
  - vendor capabilities, 76
- business intelligence. See BI
- business process management
- (BPM), 222

### C

- C++, 158, 184, 253
- cache-based sharding, 314
- caching
  - Bigtables performance, 150
  - history, 107, 118
  - key-value store for, 114
  - NoSQL, 313
  - Oracle Coherence, 126
  - scaling Bigtables, 159–160
- CAP (consistency, availability, partitioning) theorem, 45–47
- CAS (check-and-set), 43, 127
- Cassandra
  - active-active clustering, 197–198
  - advantages of, 188
  - analytics with, 195
  - block compression support, 150
  - Bloom filter support, 151
  - clusters, 194
  - cluster name, 175
  - cluster ordering in, 175
  - column name, 194–195
  - defined, 2
  - fast insertion of data, 189
  - global replication, 190
  - history of NoSQL, 10
  - indexes, 195–196
  - as logging database, 54
  - monitoring, 197
  - null values and, 14
  - overview, 190–191
  - partitions and, 46
  - security, 196
- Cassandra Query Language (CQL), 193
- CC (Common Criteria), 87
- cell-level security, 182–183
- check-and-set (CAS), 43, 127
- Chubby, 171
- CLF (Combined Log File), 355
- clocks, synchronizing, 154–155
- cloud environment
  - cluster scalability, 91
  - Cassandra NoSQL options, 77
  - MapReduce in, 397–398
  - MongoDB in, 254–255
  - NoSQL support for, 57–58
  - Riak in, 136–137
- Cloudera, 179, 184
- clusters
  - active-active clustering, 154, 197–198
  - avoiding discovery latency, 101
  - Bigtables, 145–146
  - Cassandra, 194
  - defined, 41
  - disaster recovery, 89
  - dynamic, 163
  - HDFS, 176–177
  - Neo4j, 313
