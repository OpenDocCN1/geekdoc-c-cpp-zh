difficulties with things such as in-place row editing in previous editions of Silverlight, you won't have those problems anymore. You'll also see how to make the data entry process more like a desktop application by taking advantage of the new right-click menu support in Silverlight 4. In addition to the in-place editing capabilities of the DataGrid control, you will develop a right-click menu that allows the users to delete any selected food log entries.

The final aspect of the user interface you need to consider is how you are going to allow users to add custom foods. The design sketch included a button that users can click in order to create a new custom food. You should plan on displaying a modal ChildWindow containing a DataForm where users can enter your custom food details. After the user finishes creating the custom food, you should then create a new food log entry using the custom food. Because the custom food is stored in the database, users will see the custom food in the list of results the next time they search for a food using that food name.

# Database

The food log page will require several new database tables to be created. You will need a normalized table structure that can hold both foods and food log entries. The first table required will hold all of the food information and nutrition facts. The default database that I have provided contains hundreds of foods already populated in this table but any custom foods that users create will need their own entry in this table. Table 5-1 shows the schema definition for the foods table.

# TABLE 5-1: foods

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | int | Unique identity field for food. |
| name | varchar(200) | Name of food. |
| user_id | int | ID of user associated with food. Default foods will always be associated with admin user or user_id = 1. |
| serving_size | varchar(200) | Name of serving size for food. |
| calories | float | Total calories in food. |
| protein | float | Total protein content in food. |
| carbohydrate | float | Total carbohydrate content in food. |
| fat | float | Total fat content in food. |

In addition to the foods table you also will need to create the food_logs table. This table is responsible for holding information associated with each entry that is made in the user's food log. Here you will record the date, user, and consumed food along with the number of servings. Table 5-2 shows the schema definition for this table.