# XMLAGG

XMLAGG, the aggregate function, takes XML documents or fragments of XML documents as input and produces a single XML document as output in GROUP BY queries. The aggregation contains a forest of elements. Here's an example to illustrate the concept:

```
SELECT XMLELEMENT
( NAME"City",
XMLATTRIBUTES ( c.City AS "name" ),
XMLELEMENT ( NAME"last" c.LastName )
) AS "CityList"
FROM CUSTOMER c
GROUP BY City ;
```

When run against the CUSTOMER table, this query produces the following results:

# CityList

```
<City name="Decatur">
<last>Bailey</last>
</City>
<City name="Philo">
<last>Stetson</last>
<last>Stetson</last>
<last>Wood</last>
</City>
<City name="Springfield">
<last>Abelson</last>
</City>
```

# XMLCOMMENT

The XMLCOMMENT function enables an application to create an XML comment. Its syntax is:

```
XMLCOMMENT ( 'comment content'
[RETURNING
{ CONTENT | SEQUENCE } ] )
```

For example:

```
XMLCOMMENT ( 'Back up database at 2 am every night.' )
```

would create an XML comment that looks like this:

```
<!--Back up database at 2 am every night.-->
```