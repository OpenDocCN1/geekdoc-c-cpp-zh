
## Deleting an index

If you delete a table by issuing a DROP TABLE command, you also delete any indexes associated with that table. Sometimes, however, you may want to keep a table but remove an index from it. The SQL standard doesn't define a DROP INDEX command, but most implementations include that command anyway. Such a command comes in handy if your system slows to a crawl and you discover that your tables aren't optimally indexed. Correcting an index problem can dramatically improve performance — which will delight users who've become accustomed to response times reminiscent of pouring molasses on a cold day in Vermont.

![](img/53aa434bb0522d8a751315156b105fa3_118_0.png)

## Portability Considerations

Any SQL implementation you're likely to use may have extensions that give it capabilities that the SQL standard doesn't cover. Some of these features may appear in the next release of the SQL standard. Others are unique to a particular implementation and are probably destined to stay that way.

Often extensions make it easier to create an application that meets your needs, and you'll find yourself tempted to use them. Using the extensions may be your best course, but be aware of the tradeoffs: If you ever want to migrate your application to another SQL implementation, you may have to rewrite those sections in which you used extensions that your new environment doesn't support.

The more you know about existing implementations and development trends, the better the decisions you'll make. Think about the probability of such a migration in the future — and also about whether the extension you're considering is unique to your implementation or fairly widespread. Foregoing use of an extension may be better in the long run, even if its use might save you some time now. On the other hand, you may find no reason not to use the extension. Your call.

![](img/53aa434bb0522d8a751315156b105fa3_118_1.png)

## Chapter 5

## Building a Multitable Relational Database

### In This Chapter

- Deciding what to include in a database
- Determining relationships among data items
- Linking related tables with keys
- Designing for data integrity
- Normalizing the database

In this chapter, I take you through an example of how to design a multitable database. The first step to designing any database is to identify what to include and what not to include. The next steps involve deciding how the included items relate to each other and then setting up tables accordingly. I also discuss how to use keys, which enable you to access individual records and indexes quickly.

A database must do more than merely hold your data. It must also protect the data from becoming corrupted. In the latter part of this chapter, I discuss how to protect the integrity of your data. Normalization is one of the key methods you can use to protect the integrity of a database. I discuss the various normal forms and point out the kinds of problems that normalization solves.

## Designing a Database

To design a database, follow these basic steps (I go into detail about each step in the sections that follow this list):

- 1. Decide what objects you want to include in your database.
- 2. Determine which of these objects should be tables and which should be columns within those tables.
- 3. Define tables based on how you need to organize the objects.

Optionally, you may want to designate a table column or a combination of columns as a key. Keys provide a fast way to locate a row of interest in a table.

The following sections discuss these steps in detail, as well as some other technical issues that arise during database design.

### Step 1: Defining objects

The first step in designing a database is deciding which aspects of the system are important enough to include in the model. Treat each aspect as an object and create a list of all the objects you can think of. At this stage, don't try to decide how these objects relate to each other. Just try to list them all.

![](img/53aa434bb0522d8a751315156b105fa3_121_0.png)

You may find it helpful to gather a diverse team of people who, in one way or another, are familiar with the system you're modeling. These people can brainstorm and respond to each other's ideas. Working together, you'll probably develop a more complete and accurate set of important objects than you would on your own.

When you have a reasonably complete set of objects, move on to the next step: deciding how these objects relate to each other. Some of the objects are major entities (more about those in a minute) that are crucial to giving you the results you want. Other objects are subsidiary to those major entities. Ultimately you may decide that some objects don't belong in the model at all.

### Step 2: Identifying tables and columns

Major entities translate into database tables. Each major entity has a set of attributes — the table columns. Many business databases, for example, have a CUSTOMER table that keeps track of customers' names, addresses, and other permanent information. Each attribute of a customer — such as name, street, city, state, zip code, phone number, and e-mail address — becomes a column (and a column heading) in the CUSTOMER table.

If you're hoping to find a set of rules to help you identify which objects should be tables and which of the attributes in the system belong to which tables, think again: You may have some reasons for assigning a particular attribute to one table and other reasons for assigning the same attribute to another table. You must base your judgment on two goals:

- The information you want to get from the database
- How you want to use that information

When deciding how to structure database tables, involve the future users of the database as well as the people who will make decisions based on database information. If you come up with what you think is a reasonable structure, but it isn't consistent with the way that people will use the information, your system will be frustrating to use at best — and could even produce wrong information, which is even worse. Don't let this happen! Put careful effort into deciding how to structure your tables.

![](img/53aa434bb0522d8a751315156b105fa3_122_0.png)

Take a look at an example to demonstrate the thought process that goes into creating a multitable database. Suppose you just established VetLab, a clinical microbiology laboratory that tests biological specimens sent in by veterinarians. You want to track several things, including the following:

- Clients
- Tests that you perform
- Employees
- Orders
- Results

Each of these entities has associated attributes. Each client has a name, an address, and other contact information. Each test has a name and a standard charge. Each employee has contact information as well as a job classification and pay rate. For each order, you need to know who ordered it, when it was ordered, and what test was ordered. For each test result, you need to know the outcome of the test, whether the results were preliminary or final, and the test order number.

### Step 3: Defining tables

Now you want to define a table for each entity and a column for each attribute. Table 5-1 shows how you may define the VetLab tables I introduce in the previous section.

## Table 5-1 VetLab Tables

| Table | Columns |
|---|---|
| CLIENT | Client Name |
| | Address 1 |
| | Address 2 |
| | City |
| | State |
| | Postal Code |
| | Phone |
| | Fax |
| | Contact Person |
| TESTS | Test Name |
| | Standard Charge |
| EMPLOYEE | Employee Name |
| | Address 1 |
| | Address 2 |
| | City |
| | State |
| | Postal Code |
| | Home Phone |
| | Office Extension |
| | Hire Date |
| | Job Classification |
| | Hourly/Salary/Commission |
| ORDERS | Order Number |
| | Client Name |
| | Test Ordered |
| | Responsible Salesperson |
| | Order Date |
| RESULTS | Result Number |
| | Order Number |
| | Result |
| | Date Reported |
| | Preliminary/Final |
