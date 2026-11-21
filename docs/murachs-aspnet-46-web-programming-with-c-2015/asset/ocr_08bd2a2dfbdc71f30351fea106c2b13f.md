# How to choose the version and data objects

The third and fourth steps of the Entity Data Model Wizard are shown in figure 18-2. The third step lets you select the version of the Entity Framework you want to use. By default, the Entity Framework 6.x option is selected, as shown at the top of this figure. With this option, the most current release of Entity Framework 6 will be used. This is the option this chapter uses, and this is the option you'll want to use for most new development.

If you want to use Entity Framework 5.0 instead, you can select that option. Or, you can click the link in the dialog box for this step to learn more about using an earlier version of the Entity Framework. Note that if you use a version before 6.0, some of the code that's shown in this chapter won't work.

The fourth step of the Entity Data Model Wizard lets you select the database objects that you want to include in the model. As you can see here, you can select any of the tables, views, stored procedures, and functions in the database. In this example, the Categories and Products tables are selected.

The dialog box for this step of the wizard doesn't let you select individual columns from tables and views. Instead, the entire table or view is included in the model. If that isn't what you want, you can edit the model after it's generated.

The first check box below the list of database objects affects the names that are given to the objects, or entities, in the model. When checked, the wizard will assign names that reflect whether an entity refers to a single item or multiple items. In this example, the entity that represents the Categories table will be renamed to Category because each entity object will represent a single Category. In contrast, collections of entities will be given pluralized names. Because this approach can reduce confusion, it's a good practice to use the default setting, which is to leave this check box checked.

The second check box allows entity properties that reflect the Foreign Key columns in the database tables to be created. This feature makes it easier to complete some tasks, such as data binding. As a result, it's a good practice to use the default setting for this also, which is to leave this check box checked.

The third check box determines whether any stored procedures and functions you select are imported into the Entity Data Model. Because you must import stored procedures and functions before you can work with them, you'll typically leave this check box checked. Alternatively, you can uncheck it and then import stored procedures and functions after the Entity Data Model is created. For more information on how to work with stored procedures and functions using the Entity Framework, see the Entity Framework documentation.

When you click on the Finish button from the fourth step of the wizard, you may see some Security Warning dialog boxes warning you that running a text template can potentially harm your computer. This is because of the .tt files that are created by the Entity Framework, which you'll learn about in a moment. You can click OK in any of these dialog boxes that appear.