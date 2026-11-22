The inline view is on lines 6 through 11, and the join between the i1 inline view and contact table is on line 12. The inline view must return the foreign key column in the SELECT list for it to be used later in the join on line 12. Failure to return the key column in the inline view would leave nothing to use in a join statement.

The preceding inline view can be refactored to work with a WITH clause, like this:

```
SQL> WITH inline AS
  2   (SELECT     a.contact_id
  3   ,           sa.street_address
  4   ,           a.city
  5   ,           a.state_province
  6   FROM        address a INNER JOIN street_address sa
  7   ON          a.address_id = sa.address_id)
  8   SELECT      c.first_name || ' ' || c.last_name AS person
  9   ,           inline.street_address
 10   ,           inline.city
 11   ,           inline.state_province
 12   FROM        contact c INNER JOIN inline inline
 13   ON          c.contact_id = c.contact_id;
```

Line 12 references the inline name of the inline view, which is on lines 1 to 7. Line 12 identifies an INNER JOIN between the contact table and the inline view, and line 13 provides the criteria to match values between the table and the view. Large queries have a tendency to reuse inline views in multiple places, which isn't a good thing. Inline views must be run each time they're encountered in the query. The WITH clause fixes this performance nightmare because the query is run once, given a name, and then the result sets are usable anywhere else in the query. The WITH clause gives you your first choice for subqueries, especially when you have two or more copies in the statement.

It's also possible to have multiple inline views (or global temporary tables). You list them with a designated name in a comma-delimited list. The following code shows a WITH clause with two inline views:

```
SQL> WITH inline1 AS
  2   (SELECT     a.contact_id
  3   ,           sa.street_address
  4   ,           a.city
  5   ,           a.state_province
  6   FROM        address a INNER JOIN street_address sa
  7   ON          a.address_id = sa.address_id)
  8   ,           inline2 AS
  9   (SELECT     c.first_name || c.last_name AS person
 10   ,           i.street_address
 11   ,           i.city
 12   ,           i.state_province
 13   FROM        contact c INNER JOIN inline1 i
 14   ON          i.contact_id = c.contact_id)
 15   SELECT * FROM inline2;
```