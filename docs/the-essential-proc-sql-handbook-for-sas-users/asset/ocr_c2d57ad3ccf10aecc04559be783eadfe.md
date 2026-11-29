Product Stock Check Report

| Title | Prodc ode | Stock | # of Orders | Order size | Avg. Order | % O rder Stock |
|:-----|:-----|:-----|:-----|:-----|:-----|:-----|
| Geology: Volcanos | 100140 | 400 | 2 | 820 | 410 | 90 |
| Managing Water Resources | 200578 | 6000 | 1 | 5000 | 5000 | 75 |
| The Ultimate Philosophy | 300456 | 100 | 3 | 405 | 135 | 90 |
| The Underground Economy | 300680 | 1000 | 2 | 3050 | 1525 | 90 |
| Medical Education in School | 400100 | 300 | 3 | 675 | 225 | 90 |
| Unconventional treatments | 400102 | 1000 | 1 | 1500 | 1500 | 90 |
| National Library of Medicine | 400178 | 35 | 2 | 510 | 255 | 90 |
| Medications and Maintenance | 400345 | 30 | 1 | 25 | 25 | 75 |
| New User's Guide to Computers | 500127 | 350 | 1 | 324 | 324 | 90 |
| The Maestro | 600125 | 100 | 4 | 1062 | 266 | 90 |

A table may be constructed to hold the summary information, which eliminates the need to rerun the entire query in order to report some of the summary information. Once created, simplified SELECT statements can then be issued against the new table. The summary table must only be recreated when new summary information is required. Such a solution would work well in an environment where summary information changes infrequently.

Alternatively, a virtual table or view may be constructed from such queries. Views are referenced in SELECT statements in the same fashion as tables. They are updated with the current information in the source tables each time they are accessed. Only the query used to construct the view is stored, and it is rerun when the view is referenced in a SELECT statement. They are often an ideal solution when information must be current but complex queries are required to generate routine reports.

> Tip: Views are generated when they are referenced in a SELECT statement, so they always contain the most current information.

In the next example, a view called stats is created from the stock and orders tables including the stock details as well as summary information. The SELECT statement enclosed in brackets completes the same tasks as the DATA step in the preceding example providing the columns and rows for the view. A nested CASE expression has been added to generate the values of the check variable. Each time the SELECT statement is issued against the view, the view is generated using the current stock and orders tables.