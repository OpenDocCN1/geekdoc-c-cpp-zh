# 5.1.2 Structures of Prolog facts, rules, and goals

The Prolog examples discussed so far, as well as BNF notations, show simple structures of Prolog clauses. Prolog clauses also allow each object to have the structure of a clause. Let us consider the following book database with a schema of (title, author(first, last), price, date(year, month)).

```
% Facts
book(c, author(ray, miller), 69.99, data(2009, 6)).
book(scheme, author(john, smith), 49.99, date(2003, 5)).
book(prolog, author(mary, lee), 59.99, date(1993, 7)).
book(compiler, author(elaine, sanders), 109.99, date(2012, 5)).
book(os, author(elaine, sanders), 129.99, date(1993, 4)).
```

```
% Rules
authorship(Author, Title) :- book(Title, Author, _, _).
cost(Title, Price) :- book(Title, _, Price, _).
more_expensive(Title1, Title2) :- book(Title1, _, P1, _),
book(Title2,_, P2, _), P1 > P2.
newer(Title1, Title2) :- book(Title1,_, _, date(Y1, M1)),
book(Title2,_, _, date(Y2, M2)), (Y1 < Y2 ; (Y1:=Y2, M1<M2)).
```

```
/* Goals to ask */
book(c, Who, _, Published_on).
authorship(Who, What).
cost(prolog, Howmuch).
more_expensive(MoreExpensiveTitle, compiler).
newer(prolog, NewerBook).
newer(scheme, NewerBook).
*/
```

In this example, the object author itself is a clause, with the predicate = author and with two objects first and last. The object date is also a clause with year and month as its object.

The last two rules combine the queries with arithmetic operations, where the prices and publication dates are compared. In the rule newer/2, the years are compared first. If the years are equal, then the months are compared.

To query about data using the facts, we need to provide four arguments. For the arguments we do not care about, we can use an anonymous variable (underscore). We can incorporate the “don’t care” arguments into a few rules, so that the queries only need to provide the variables needed. Based on this idea, we defined a number of rules with two objects. Below is the query results of executing the goals listed as comments in the example above:

```
?- book(c, Who, _, Published_on).
Published_on = date(2009, 6)
Who = author(ray, miller)
```

This question asks “Who” is the author of the title “c” and what is the date of publication? We do not care about the price and thus an anonymous variable (underscore) is used in its place.