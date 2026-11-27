
## Part II

## Using SQL to Build Databases

![](img/53aa434bb0522d8a751315156b105fa3_94_0.png)

### In this part...

- Creating simple structures
- Establishing relationships between tables
- Visit www.dummies.com/extras/sql for great Dummies content online.

## Building and Maintaining a Simple Database Structure

### In This Chapter

- Using RAD to build, change, and remove a database table
- Using SQL to build, change, and remove a database table
- Migrating your database to another DBMS

Computer history changes so fast that sometimes the rapid turnover of technological generations can be confusing. High-level (so-called third-generation) languages such as FORTRAN, COBOL, BASIC, Pascal, and C were the first languages used to build and change large databases. Later languages included some specifically designed for use with databases — such as dBASE, Paradox, and R:BASE. (So were these third-and-a-half-generation languages?) Never mind. The next step in this progression was the emergence of development environments such as Access, PowerBuilder, and C++ Builder, the so-called fourth-generation languages (4GLs). Now things have moved beyond the fourth-generation languages to rapid application development (RAD) tools and integrated development environments (IDEs) such as Eclipse and Visual Studio .NET, which can be used with many of a number of languages (such as C, C++, C#, Python, Java, Visual Basic, or PHP). You use them to assemble application components into production applications.

> Because SQL is not a complete language, it doesn't fit tidily into one of the generational categories I just mentioned. Nor is it an IDE. It makes use of commands in the manner of a third-generation language, but it is essentially nonprocedural, like a fourth-generation language. No matter how you classify SQL, you can use it in conjunction with an IDE or with older third-and fourth-generation development tools. You can write the SQL code yourself, or you can move objects around onscreen and have the development environment generate equivalent code for you. The commands that go out to the remote database are pure SQL in either case.

In this chapter, I take you through the process of using a RAD tool to build, alter, and drop a simple table, and then I discuss how to build, alter, and drop the same table using SQL.

## Using a RAD Tool to Build a Simple Database

People use databases because they want to keep track of important information. Sometimes the information that they want to track is simple, and sometimes it’s not. A good database management system provides what you need in either case. Some DBMSs give you SQL. Others, such as RAD tools, give you an object-oriented graphical environment. Some DBMSs support both approaches. In the following sections, I show you how to build a simple single-table database by using a graphical database design tool. I use Microsoft Access in my examples, but the procedure is similar for other Windows-based development environments.

## Deciding what to track

The first step when you create a database is to decide what you want to track. For example, imagine you’ve just won $248 million in the Powerball lottery. (It’s okay to imagine something like this. In real life, it’s about as likely as finding your car squashed by a giant meteorite.) Friends and acquaintances you haven’t heard from in years are suddenly coming out of the woodwork. Some have surefire, can’t-miss business opportunities in which they want you to invest. Others represent worthy causes that could benefit from your support. As a good steward of your new wealth, you realize that some business opportunities aren’t as good as others, and some causes aren’t as worthy as others. You decide to put all the options into a database so you can keep track of them and make fair and equitable judgments.

You decide to track the following information about your friends and relations:

- First name
- Last name
- Address
- City
- State or province
- Postal code
- Phone
- How known (your relationship to the person)
- Proposal
- Business or charity

You decide to put all the listed items into a single database table; you don't need something elaborate.

## Creating a database table

When you fire up your Access 2013 development environment, you're greeted by the screen shown in Figure 4-1. From there, you can build a database table in several different ways. I start with Datasheet view because that approach shows you how to create a database from the ground up. Read on.

![](img/53aa434bb0522d8a751315156b105fa3_98_0.png)

Figure 4-1: The Microsoft Access opening screen.

## Building a database table in Datasheet view

By default, Access 2013 opens in Datasheet view. To build an Access database in Datasheet view, double-click the Blank Desktop Database template.

Your Access datasheet stands ready for you to start entering data into Table 1, the first table in your database, as shown in Figure 4-2. You can change the table name to something more meaningful later. Access gives your new database the default name Database1 (or Database3 if you’ve already created 30 databases and not bothered to give them meaningful names). It’s better to give the database a meaningful name at the outset just to avoid confusion.

![](img/53aa434bb0522d8a751315156b105fa3_99_0.png)

Figure 4-2: The Datasheet view in the Access development environment.

![](img/53aa434bb0522d8a751315156b105fa3_99_1.png)

That’s the start-from-scratch method, but you have several different ways to create an Access database table. This next one uses Design view.

## Building a database table in Design view

In Datasheet view (refer to Figure 4-2), building a database table is pretty easy: You just start entering data. That approach, however, is prone to errors, because details are easy to overlook. A better way to create a table is in Design view by following these steps:

- With Access open in Datasheet view (the default), click the Home tab on the Ribbon and then click View below the icon in the upper-left corner of the window. Choose Design View from the drop-down menu.

When you choose Design View, a dialog box pops up and asks you to enter a table name.

- Enter POWER (for your Powerball winnings) and click OK.

The Design view (shown in Figure 4-3) appears.

![](img/53aa434bb0522d8a751315156b105fa3_100_0.png)

Figure 4-3: The Design view's starting screen.

Notice that the window is divided into functional areas. Two of them are especially useful in building database tables:

- **Design view options:** A menu across the top of the window offers Home, Create, External Data, Database Tools, and Design options. When the Ribbon is displayed, the tools available in Design view are represented by the icons just below the menu. In Figure 4-3, the highlighting shows that the Design and Primary Key icons are selected.

- **Field Properties pane:** In this area for defining database fields, the cursor is blinking in the Field Name column of the first row. Access is suggesting that you specify a primary key here, name it ID, and give it the AutoNumber data type.

AutoNumber, an Access data type, isn't a standard SQL type; it increments an integer in the field by one automatically every time you add a new record to a table. This data type guarantees that the field you use as a primary key won't be duplicated and will thus stay unique.

- In the Field Properties area, change the primary key's Field Name from ID to ProposalNumber.

The suggested Field Name for the primary key, ID, just isn't very informative. If you get into the habit of changing it to something more meaningful (and/or providing additional information in the Description column), it's easier to keep track of what the fields in your database are for. Here the field name is sufficiently descriptive.

Figure 4-4 shows the database table's design at this point.

![](img/53aa434bb0522d8a751315156b105fa3_101_0.png)

Figure 4-4: Using a descriptive field name to define the primary key.

- In the Field Properties pane, check the assumptions that Access has made automatically about the ProposalNumber field.

Figure 4-4 shows the following assumptions:

- The Field Size has been set to Long Integer.
- New Values are obtained by incrementing.
- Indexing is called for and duplicates are not allowed.
- Text alignment is general.

As is often the case, the assumptions Access makes are fine for what you want to do. If any of the assumptions are incorrect, you can override them by entering new values.

- Specify the rest of the fields you want this table to have.

Figure 4-5 shows Design view after you've entered the FirstName field.
