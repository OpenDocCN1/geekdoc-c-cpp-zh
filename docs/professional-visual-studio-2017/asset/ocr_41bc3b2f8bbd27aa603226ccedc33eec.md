(that is, stored procedures). On the left side of the tool window are two icons, enabling you to swap the view between mapping to tables and views, to mapping to functions. However, focus here just on the features of mapping entity properties to tables and views.

| Column | Operator | Value / Property |
| :--- | :--- | :--- |
| Tables | | |
| Maps to SalesOrderDetail | | |
| <Add a Condition> | | |
| Column Mappings | | |
| SalesOrderID : int | <-> | SalesOrderID : Int32 |
| SalesOrderDetailID : int | <-> | SalesOrderDetailID : Int32 |
| CarrierTrackingNumber : varchar | <-> | CarrierTrackingNumber : String |
| OrderQty : smallint | <-> | OrderQty : Int16 |
| ProductID : int | <-> | ProductID : Int32 |
| SpecialOfferID : int | <-> | SpecialOfferID : Int32 |
| UnitPrice : money | <-> | UnitPrice : Decimal |
| UnitPriceDiscount : money | <-> | UnitPriceDiscount : Decimal |
| LineTotal : numeric | <-> | LineTotal : Decimal |
| rowguid : uniqueidentifier | <-> | rowguid : Guid |
| ModifiedDate : datetime | <-> | ModifiedDate : DateTime |
| <Add a Table or View> | | |

# FIGURE 27-10

The table/view mapping has a hierarchy (under the Column column) showing the tables mapped to the entity, with its columns underneath it. To these columns you can map properties on your entity (under the Value/Property column) by clicking in the cell, opening the drop-down list that appears, and selecting a property from the list. A single entity may map to more than one database table/view (bringing two or more tables/views into a single entity). To add another table/view to the hierarchy to map to your entity, click in the bottom row where it says <Add a Table or View> and select a table/view from the drop-down list. When you add a table to the Mapping Details tool window for mapping to an entity, it automatically matches columns with the same name to properties on the entities and creates a mapping between them. Delete a table from the hierarchy by selecting its row and pressing the Delete key. Conditions are a powerful feature of the Entity Framework that enable you to selectively choose which table you want to map an entity to at run time based on one or more conditions that you specify. For