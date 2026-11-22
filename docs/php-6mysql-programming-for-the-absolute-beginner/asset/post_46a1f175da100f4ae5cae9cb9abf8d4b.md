
- Use the AS clause to clarify your output. This provides an alias for the column and provides a nicer output. The ‘as’ component will show up as the column heading on the output table.
- Modify the FROM clause so it indicates both of the tables you’re pulling data from. The FROM clause up to now has only specified one table. In this example, it’s necessary to specify that data will be coming from two different tables.
- Indicate how the tables will be connected using a modification of the WHERE clause.
- The order of the table names in the WHERE clause does not matter, but getting the case incorrect can cause problems in some versions of MySQL.

## Examining a Join without a WHERE Clause

The WHERE clause helps clarify the relationship between two tables. As an explanation, consider the following query:

```
SELECT
agent.name AS 'agent',
operation.name AS 'operation',
FROM
agent, operation
ORDER BY agent.name;
```

This query is much like the earlier query, except it includes the operationID field from each table and it omits the WHERE clause. You might be surprised by the results, which are shown in Table 11.16.

The results of this query are called a Cartesian join, which shows all possible combinations of agent and operation. Of course, you don’t really want all the combinations—only those combinations where the two tables indicate the same operation ID.

## Adding a WHERE Clause to Make a Proper Join

Without a WHERE clause, all possible combinations are returned. The only concern-worthy records are those where the operationID fields in the agent and operation tables have the same value. The WHERE clause returns only those values joined by a common operation ID.

The secret to making this work is the operationID fields in the two tables. You’ve already learned that each table should have a primary key. The primary key field is used to uniquely identify each database record. In the agents table, agentID is the primary key. In operations, operationID is the primary key. (You might note my unimaginative but very useful naming convention here.)

## TABLE 11.16 CARTESIAN JOIN BETWEEN AGENT AND OPERATION TABLES

| agent | agent Op ID | Op Op ID | operation |
|---|---|---|---|
| Blackford | 1 | 1 | Dancing Elephant |
| Blackford | 1 | 2 | Enduring Angst |
| Blackford | 1 | 3 | Furious Dandelion |
| Bond | 1 | 1 | Dancing Elephant |
| Bond | 1 | 2 | Enduring Angst |
| Bond | 1 | 3 | Furious Dandelion |
| Cardinal | 2 | 2 | Enduring Angst |
| Cardinal | 2 | 1 | Dancing Elephant |
| Falcon | 1 | 1 | Dancing Elephant |
| Falcon | 1 | 2 | Enduring Angst |
| Falcon | 1 | 3 | Furious Dandelion |
| Rahab | 3 | 1 | Dancing Elephant |
| Rahab | 3 | 2 | Enduring Angst |
| Rahab | 3 | 3 | Furious Dandelion |

I was able to take all data that refers to the operation out of the agent table by replacing those fields with a field that points to the operations table's primary key. A field that references the primary key of another table is called a foreign key. Primary and foreign keys cement the relationships between tables.

## Adding a Condition to a Joined Query

Of course, you can still use the WHERE clause to limit which records are shown. Use the AND structure to build compound conditions. For example, this code returns the code name and operation name of every agent whose code name begins with B:

```
SELECT
agent.name AS 'agent',
operation.name AS 'operation',
FROM
agent, operation
WHERE
agent.operationID = operation.operationID
AND agent.name LIKE 'B%';
```

## THE TRUTH ABOUT INNER JOINS

You should know that the syntax I provided here is a convenient shortcut supported by most DBMS systems. The inner join's formal syntax looks like this:

```
SELECT agent.name, operation.name
FROM
agent INNER JOIN operation
ON agent.OperationID = operation.OperationID ORDER BY agent.name;
```

Many data programmers prefer to think of the join as part of the WHERE clause and use the WHERE syntax. A few SQL databases (notably many offerings from Microsoft) do not allow the WHERE syntax for inner joins and require the INNER JOIN to be specified as part of the FROM clause. When you use this INNER JOIN syntax, the ON clause indicates how the tables will be joined.

## Creating a View to Store a Join

Very often, you'll use a query to link up two (or more) tables that have been broken up by the normalization process. The VIEW statement that simplifies SQL functions can also be used to encode joins and make them easier to work with:

```
####################################
# build agent operation view
####################################
CREATE VIEW agentOpView AS
SELECT
agent.name AS 'agent',
operation.name AS 'operation',
operation.description AS 'task',
operation.location AS 'location'
FROM
agent, operation
WHERE
agent.operationID = operation.operationID;
```

This code is just an SQL SELECT statement linking together the agent and operation tables. I embedded the query in a CREATE VIEW structure, naming the view agentOpView. Notice that all the data fields (but none of the keys) are available in the views, and I gave names to each field that hide the original table relationship. When you run this code, your database will show a ‘view’, which looks a lot like a table. You can run a query on it, as shown in Table 11.17.

```
SELECT * FROM agentOpView
```

| agent | age | operation | task | location |
|---|---|---|---|---|
| Bond | 46 years, 11 months | Dancing Elephant | Infiltrate suspicious zoo | London |
| Falcon | 33 years, 2 months | Dancing Elephant | Infiltrate suspicious zoo | London |
| Cardinal | 29 years, 6 months | Enduring Angst | Make bad guys feel really guilty | Lower Volta |
| Blackford | 51 years, 9 months | Enduring Angst | Make bad guys feel really guilty | Lower Volta |
| Rahab | 26 years, 10 months | Furious Dandelion | Plant crabgrass in enemy lawns | East Java |

With agentOpView in place, I can run queries against agentOpView as if it were a real table. The view doesn't really hold any data at all. It's just a placeholder for the query that joins up the two tables. But it's as easy to use as a real table, so you can do SELECT queries on the view as if it were a real table:

```
SELECT agent, location FROM agentOpView WHERE operation LIKE 'E%';
```

Views hide the join to make the data easier to use. Of course, you can't do INSERT or UPDATE queries on a view, because it doesn't really hold any data. Still, views make normalized data a lot easier to use than it used to be.

It's interesting that the outcome of this view is looking very much like the original badSpy database (at least to the end user) but the data underneath is much safer and better organized than it was in the original data structure.

## BUILDING A LINK TABLE FOR MANY-TO-MANY RELATIONSHIPS

Once you've created an ER diagram, you can create new tables to handle all the one-to-many relationships. It's a little less obvious what to do with many-to-many relationships, such as the link between agents and skills. Recall that each agent can have many skills, and several agents can use each skill. The best way to handle this kind of situation is to build a special kind of table.

## Enhancing the ER Diagram

Figure 11.3 shows a new version of the ER diagram that eliminates all many-to-many relationships.

![](img/0491b556bd59d854a92ff3f00714cc3a_437_0.png)

FIGURE 11.3 This improved ER diagram uses a link table.

The ER diagram in Figure 11.3 improves on the earlier version shown in Figure 11.2 in a number of ways.

- I added (PK) to the end of every primary key.
- I added (FK) to the end of every foreign key.
- The placements of the lines in the diagram are now much more important. I now draw a line only between a foreign key reference and the corresponding primary key in the other table. Every relationship should go between a foreign key reference in one table and a primary key in the other.
- The other main improvement is the addition of the agent_specialty table. This table is interesting because it contains nothing but primary and foreign keys. Each entry in this table represents one link between the agent and specialty tables. All the actual data
