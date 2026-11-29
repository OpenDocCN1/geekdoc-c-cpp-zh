| clientno | address | country |
|---|---|---|
| 1001 | 6015 Pine Street | USA |
| 2010 | 951 South King Drive | USA |
| 3007 | 200 Trinity St. | UK |
| 4008 | 6D Lor L Amps | Singapore |
| 5005 | 1025 North Terrace | Australia |
| 6090 | Flemmingstr. 270 | Germany |
| 7008 | 190 rue do l' Arc de Triomphe | France |
| 8003 | 359 T 41" at Dunbar | Canada |

| clientno | company |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Sydney |
| 5005 | University of Adelaide |
| 6090 | Heymann's |
| 7008 | Cosmos 2000 |
| 8003 | Lawrence Books |

![](bbox=[0.2, 0.35, 0.75, 0.43])

| | clientno | company | country | address |
|---|---|---|---|---|
| First Result Set | 1001 | University of Texas | USA | 6015 Pine Street |
| | 2010 | Chicago State University | USA | 951 South King Drive |
| Second Result Set | 1001 | University of Texas | USA | 200 Trinity St. |
| | 2010 | Chicago State University | USA | 200 Trinity St. |
| | 3007 | Heffers Booksellers | UK | 200 Trinity St. |
| | 4008 | National University of Sydney | Singapore | 200 Trinity St. |
| | 5005 | University of Adelaide | Australia | 200 Trinity St. |
| | 6090 | Heymann's | Germany | 200 Trinity St. |
| | 7008 | Cosmos 2000 | France | 200 Trinity St. |
| | 8003 | Lawrence Books | Canada | 200 Trinity St. |

> **Tip:** The join product is generally sorted on the column or columns upon which the join is built. Use the ORDER BY clause to control sorting in your report.

It is possible for more than one row in a table to match or join with a row in another table. If you review the highlighted rows in the example, you will notice that there are two rows in the *orders* table that have a value of 5005 for the client number (clientno). When the tables are joined on the clientno column, each of these rows combined with the row in the *client* table with the same value. The results of the SQL query are shown in the next example.