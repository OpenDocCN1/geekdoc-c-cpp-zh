# # XMLFOREST

The XMLFOREST operator produces a list, or forest, of XML elements from a list of relational values. Each of the operator's values produces a new element. Here's an example of this operator:

```
SELECT c.LastName,
       XMLFOREST (c.City,
                  c.AreaCode,
                  c.Telephone ) AS "Result"
FROM CUSTOMER c
WHERE LastName = "Abelson" OR LastName="Bailey" ;
```

This snippet produces the following output:

| LastName | Result |
|---|---|
| Abelson | <City>Springfield</City><AreaCode>714</AreaCode><Telephone>555-1111</Telephone> |
| Bailey | <City>Decatur</City><AreaCode>714</AreaCode><Telephone>555-2222</Telephone> |

# # XMLCONCAT

XMLCONCAT provides an alternate way to produce a forest of elements by concatenating its XML arguments. For example, the following code:

```
SELECT c.LastName,
       XMLCONCAT(
         XMLELEMENT ( NAME"first", c.FirstName,
                      XMLELEMENT ( NAME"last", c.LastName)
                      ) AS "Result",
       FROM CUSTOMER c,
```

produces these results:

| LastName | Result |
|---|---|
| Abelson | <first>Abe</first><last>Abelson</last> |
| Bailey | <first>Bill</first><last>Bailey</last> |