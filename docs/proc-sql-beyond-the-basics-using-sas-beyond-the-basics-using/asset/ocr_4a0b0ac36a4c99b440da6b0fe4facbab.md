When a pattern search for a specific number of characters is needed, using the LIKE predicate with the underscore ( _ ) provides a way to pattern match character-by-character. Thus, a single underscore ( _ ) in a specific position acts as a wildcard placement holder for that position only. Two consecutive underscores ( __ ) act as a wildcard placement holder for those two positions. Three consecutive underscores act as a wildcard placement holder for those three positions. And so forth. In the next example, the first position used to search product type contains the character "P", and the next five positions (represented with five underscores) act as a placeholder for any value.

# SQL Code

```
PROC SQL;
SELECT PRODNAME,
       PRODTYPE,
       PRODCOST
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) LIKE 'P____';
QUIT;
```

# Results

| Product Name | Product Type | Product Cost |
|---|---|---|
| AnalogPhone | Phone | $35.00 |
| DigitalPhone | Phone | $175.00 |
| OfficePhone | Phone | $130.00 |

The next example illustrates a pattern search of product name (PRODNAME) where the first three positions are represented as a wildcard; the fourth position contains the lowercase character "a", followed by any combination of uppercase or lowercase characters.

# SQL Code

```
PROC SQL;
SELECT PRODNAME
FROM PRODUCTS
WHERE PRODNAME LIKE '_ _a%';
QUIT;
```

# Results

| Product Name |
|---|
| Dream Machine |
| Database Software |