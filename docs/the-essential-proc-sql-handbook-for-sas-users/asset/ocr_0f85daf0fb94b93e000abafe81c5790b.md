```
```sql
stock                 num,
yrPubl                num,
prodCode              char(6),
price                 num,
constraint stock_pk primary key(prodcode)
);
CREATE table orders (
    prodCode          char(6),
    ord_date          date,
    quantity          num,
    totsale           num,
    currency          char(3),
    delcode           char(3),
    clientNo          num,
    invoice           char(10),
constraint prod_fk foreign key(prodcode)references stock
    on delete set null on update cascade
);
```
```

Once a FOREIGN KEY constraint has been established, each value entered into the column must be present in the linked column in the reference table.

**Tip:** For an example of how to create and populate a set of tables with common values in a column linked by a primary key-foreign key relationship, refer to the “Putting it all together” example in Chapter 6, “Creating and Managing Tables and Views.”

# Data integrity

Foreign keys help ensure data integrity when loading data. All allowed values for a column are stored in a separate validation table linked to the main table by a foreign key relationship. The *stock* table acts as a validation table for the *orders* table. With the foreign key relationship built on the product code (prodcode) column, only orders with a product code in the stock table can be entered.

**Tip:** Inserting data into tables that have primary and foreign key links requires careful thought. An entry is usually made into the table with the controlling foreign key first. For example, a product code must be entered in the *stock* table before an entry in the *orders* table for that product can be made. More information on creating tables and inserting data is included in Chapter 6, “Creating and Managing Tables and Views.”

Foreign keys are often used in interactive applications where a user is allowed to select a choice from a list or menu. The items in the list are often taken from validation tables that contain unique entries and descriptive details relating to each entry. Details relating to each book are stored in the *stock* table. To access this information, you create a join between the *stock* and the *orders* table. This ensures consistency when descriptions and