Because the arguments are named, they can be written in any order without a danger of them being confused.

The second enhancement added in SQL:2011 is the addition of default input arguments. You can specify a default argument for the input parameter. After you do that, you don't need to specify an input value in the CALL statement; the default value is assumed. (Of course, you would want to do this only if the default value were in fact the value you wanted to send to the procedure.)

Here's an example of that usage:

```
EXEC SQL
CREATE PROCEDURE ChessMatchScore
( IN score CHAR (3) DEFAULT '1-0',
OUT result CHAR (10) )
BEGIN ATOMIC
CASE
WHEN score = '1-0' THEN
SET result = 'whitewins' ;
WHEN '0-1' THEN
SET result = 'blackwins' ;
ELSE
SET result = 'draw' ;
END CASE
END ;
```

You can now call this procedure thusly with the default value:

```
CALL ChessMatchScore (:Outcome) ;
```

Of course, you would only want to do this if the default value was in fact the value you wanted to send to the procedure.

# # Stored Functions

A stored function is similar in many ways to a stored procedure. Collectively, the two are referred to as stored routines. They are different in several ways, including the way in which they are invoked. A stored procedure is invoked with a CALL statement, and a stored function is invoked with a function call, which can replace an argument an SQL statement. The following is an example of a function definition, followed by an example of a call to that function:

```
CREATE FUNCTION PurchaseHistory (CustID)
RETURNS CHAR VARYING (200)
BEGIN
DECLARE purch CHAR VARYING (200)
```