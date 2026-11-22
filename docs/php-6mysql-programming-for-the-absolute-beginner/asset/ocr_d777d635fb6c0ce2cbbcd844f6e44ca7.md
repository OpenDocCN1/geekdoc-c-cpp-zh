Comparison operators are easy to understand for numeric data, such as integers and real numbers. It's not quite so obvious how a language will treat text comparisons. SQL has developed some standard rules, but each implementation might be somewhat different. SQL generally works in a case-insensitive way, so Yak-Bot would match yak-bot or YAK-BOT. Also, the < and > operators refer to alphabetic order, so the following selects all the records where the hero's name starts with A, B, or C.

```
```sql
SELECT *
FROM hero
WHERE name < 'D';
```
```

# ## Using the LIKE Clause for Partial Matches

Often you do not know the exact value of a field you are trying to match. The LIKE clause allows you to specify partial matches. For example, which heroes have some sort of super power? This query returns each hero whose power begins with the value Super:

```
```sql
SELECT *
FROM hero
WHERE power LIKE 'Super%';
```
```

The percent sign (%) can be a wild card, which indicates any character, any number of times. You can use a variation of the LIKE clause to find information about all heroes with a transportation scheme that starts with the letter B:

```
```sql
SELECT name, transportation
FROM hero
WHERE transportation LIKE 'B%';
```
```

You can also use the underscore character (_) to specify one character.

The simple wildcard character support in SQL is sufficient for many purposes. If you like regular expressions, you can use the REGEXP clause to specify whether a field matches a regular expression. This is a very powerful tool, but it is an extension to the SQL standard. It works fine in MySQL, but it is not supported in all SQL databases.

# ## Generating Multiple Conditions

You can combine conditions with AND, OR, and NOT keywords for more complex expressions. For example, the following code selects those heroes whose transportation starts with B and who have a power with super in its name.