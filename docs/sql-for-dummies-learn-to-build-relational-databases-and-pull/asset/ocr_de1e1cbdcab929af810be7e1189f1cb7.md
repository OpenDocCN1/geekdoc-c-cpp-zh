how a correlated subquery may use the IN predicate, ask the same question that came up with the EXISTS predicate: What are the names and phone numbers of the contacts at all of Zetec’s customers in California? You can answer this question with a correlated IN subquery:

```
SELECT *
FROM CONTACT
WHERE 'CA' IN
(SELECT CustState
FROM CUSTOMER
WHERE CONTACT.CustID = CUSTOMER.CustID );
```

The statement is evaluated for each record in the CONTACT table. If, for that record, the CustID numbers in CONTACT and CUSTOMER match, then the value of CUSTOMER.CustState is compared to 'CA'. The result of the subquery is a list that contains, at most, one element. If that one element is 'CA', the WHERE clause of the enclosing statement is satisfied, and a row is added to the query’s result table.

# Subqueries introduced with comparison operators

A correlated subquery can also be introduced by one of the six comparison operators, as shown in the next example.

Zetec pays bonuses to its salespeople based on their total monthly sales volume. The higher the volume, the higher the bonus percentage is. The bonus percentage list is kept in the BONUSRATE table:

| MinAmount | MaxAmount | BonusPct |
| :--- | :--- | :--- |
| 0.00 | 24999.99 | 0. |
| 25000.00 | 49999.99 | 0.1 |
| 50000.00 | 99999.99 | 0.2 |
| 100000.00 | 249999.99 | 0.3 |
| 250000.00 | 499999.99 | 0.4 |
| 500000.00 | 749999.99 | 0.5 |
| 750000.00 | 999999.99 | 0.6 |

If a person’s monthly sales are between $100,000.00 and $249,999.99, the bonus is 0.3 percent of sales.

Sales are recorded in a transaction master table named TRANSMASTER:

| Column | Type | Constraints |
| :--- | :--- | :--- |
| TransID | INTEGER | PRIMARY KEY |
| CustID | INTEGER | FOREIGN KEY |
| EmpID | INTEGER | FOREIGN KEY |