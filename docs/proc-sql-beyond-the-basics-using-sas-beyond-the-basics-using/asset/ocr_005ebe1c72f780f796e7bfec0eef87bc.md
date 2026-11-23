# SAS Log Results

```
PROC SQL;
SELECT *
FROM PROD.MANF_VIEW;
NOTE: The query requires remerging summary statistics back with the
      original data.
QUIT;
NOTE: PROCEDURE SQL used:
      real time           0.05 seconds
```

# Results

| | Manufacturer Number | Manufacturer Name |
|---|---|---|
| $1,296.00 | 500 | KPL Enterprises |

# Nesting Views

An important feature of views is that they can be based on other views. This is called *nesting*. One view can access data that comes through another view. In fact, there isn't a limit to the number of view layers that can be defined. Because of this, views can be a very convenient and flexible way for programmers to retrieve information. Although the number of views that can be nested is virtually unlimited, programmers should use care to avoid nesting views too deeply. Performance-related and maintenance-related issues can result, especially if the views are built many layers deep.

To see how views can be based on other views, two views will be created—one view that references the PRODUCTS table and the other view that references the INVOICE table. In the first example, WORKSTATION_PRODUCTS_VIEW includes only products that are related to workstations and excludes the manufacturer number. The view produces the result displayed below.

# SQL Code

```
PROC SQL;
CREATE VIEW WORKSTATION_PRODUCTS_VIEW AS
SELECT PRODNUM, PRODNAME, PRODTYPE, PRODCOST
FROM PRODUCTS
WHERE UPCASE(PRODTYPE)="WORKSTATION";
QUIT;
```