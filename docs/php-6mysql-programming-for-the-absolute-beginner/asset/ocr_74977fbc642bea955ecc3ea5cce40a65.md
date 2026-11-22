The illustration in Figure 12.10 is sometimes called a state diagram. This kind of illustration identifies what particular problems need to be solved and indicates modules that might be able to solve these problems.

I began the process by thinking about everything that a data-management system should be able to do. Each major idea is broken into a module. A module often represents a single functional entity, related to solving a specific problem. A PHP program often (although not always) supports each PHP page.

# ## The View Query Module

Obviously, users should be able to get queries from the database. This is one of the most common tasks of the system. I decided that the View Query module should be able to view any query sent to it and display an appropriate result.

# ## The Edit Table Module

The other primary task in a data system is data definition, which includes adding new records, deleting records, and updating information. This kind of activity can be destructive, so it should be controlled using some kind of access system. All data definition is based on the database's underlying table structure, so it is important to allow the three main kinds of data manipulation (editing, deletion, and updating) on each table.

The Edit Table module provides the interface to these behaviors. It shows all the current records in a table and lets the user edit or delete any particular record. It also has a button that allows the user to add a new record to this table. It's important to see that Edit Table doesn't actually cause anything to change in the database. Instead, it serves as a gateway to several other editing modules.

# ## The Edit Record and Update Record Modules

If you look back at the state diagram, you see the Edit Table module leading to three other modules. The Edit Record module shows one record and allows the user to edit the data in the record. However, the database isn't actually updated until the user submits changes, so editing a record is a two-step process. After the user determines changes in the Edit Record module, program control moves on to the Update Record module, which actually processes the request and makes the change to the database.

# ## The Add Record and Process Add Modules

Adding a record is similar to editing, as it requires two passes. The first module (Add Record) generates a form that allows the user to input the new record details. Once the user has