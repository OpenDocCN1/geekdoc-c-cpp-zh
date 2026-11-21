# A. Single Product index linking to all orders

| Row Key | Column family:name | Column family:name | Column family:name |
|---|---|---|---|
| Product-1234 | "Order-34 value: -" | | |
| Product-435 | "Order-34 value: -" | | "Order-93 value: -" |
| Product-9342 | | "Order-78 value: -" | |

# B. Compound index on Product and County purchaser resided in

| Row Key | Column family:name | Column family:name | Column family:name |
|---|---|---|---|
| Product-1234_County:Derbyshire | "Order-34 value: -" | | |
| Product-435_County:Derbyshire | "Order-34 value: -" | | |
| Product-435_County:Norfolk | | | "Order-93 value: -" |
| Product-9342_County:Suffolk | | "Order-78 value: -" | |

Figure 10-2 Secondary index tables in a Bigtable database.

Hypertable is a notable exception because it does provide limited key qualifier indexes (used to check whether a column exists for a given row) and value indexes (used for equals, starts with, and regular expression matches). These indexes do not support ranged less-than or greater-than queries, though.

Other general-purpose indexing schemes are available for use with Bigtable clones. One such project is Culvert (https://github.com/booz-allen-hamilton/culvert). This project aimed to produce a general-purpose secondary indexing approach for multiple Bigtable implementations over HDFS. HBase and Accumulo are supported.

This project has been dormant since January 2012, but the code still works. In the future it may no longer work with the latest databases, requiring organizations to build their own version. This means knowing about Culvert's approach could help you design your own indexing strategy.

Commercial support vendors, such as Sqrrl Enterprise for Accumulo, provide their own proprietary secondary indexing implementations. If you need this type of indexing, do consider those products. Similarly, the Solr search engine has also been used on top of Bigtable clones.