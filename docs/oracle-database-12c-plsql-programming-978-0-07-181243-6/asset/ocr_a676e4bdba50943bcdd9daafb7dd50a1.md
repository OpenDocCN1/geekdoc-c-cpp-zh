**entity-relationship (ER) model** A graphical drawing that shows a collection of tables as symbols and identifies their connecting binary relationships through a series of lines.

**equijoin** A join between two tables or instances of one table based on the equality of values in the primary and foreign key columns.

**field** An attribute (or element) of a primitive or user-defined data type. A field is one element of a row and one instance of the column's data type. A field can have a fixed or variable size. The field descriptor belongs with the record descriptor for rows of a table.

**file** A repository of data. The data can be a set of binary or ASCII bytes representing information such as an image, program, or document.

**file system** Manages files, which are data repositories. Typically, file systems manage the storage, access, and retrieval of files.

**flattened object** See collapsed object.

**foreign key** One or a set of attributes (or elements) that maps to a primary key made up of one or a set of attributes (or elements). The primary key is typically in another table but can be in the same table as the foreign key. This type of relationship is a one-to-many binary relationship. The table holding the primary key is the one-side of the binary relationship, and the table holding the foreign key is the many-side of the binary relationship. A self-referencing one-to-many relationship exists when both the primary and foreign keys exist in the same table.

**formal parameter list** A list of parameters included in the definition of a stored program (such as a function, procedure, package function or procedure, or object method). It represents the position, data type, and any default values for the parameters, and whether they're pass-by-value or pass-by-reference parameters.

**forward engineering** The process of using a SQL script to create an ER model. See also entity-relationship (ER) model.

**FROM clause** Identifies the tables that will be used in a query or a SELECT statement.

**function** A subroutine that may have a parameter list of one or more formal parameters and a return type that maps to a SQL or PL/SQL data type. The formal parameters are inputs to the function, and, in some cases, outputs. Parameters have three modes of operation: as an input only, as an output only, or as both an input and an output. A function with input-only parameters is a pass-by-value function, while a function is a pass-by-reference function when at least one parameter acts as either an OUT-only mode parameter or an IN OUT mode parameter.

**functional dependency** A dependency that exists when an attribute or a set of attributes (or elements) depends on exactly one other unique attribute or set of attributes. For example, a movie of PG by the Motion Picture Association of America is an example of a functional dependency because the PG rating is wholly dependent on the rating body. This is shown as a functional dependency with the following notation:

Rating Agency → Rating