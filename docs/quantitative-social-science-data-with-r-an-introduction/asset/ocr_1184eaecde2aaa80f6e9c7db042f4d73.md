|   |   |   |
|---|---|---|
| 4 | 5 | 10 |
| 5 | 2 | 4 |
| 6 | 1 | 2 |
| 7 | 4 | 8 |
| 8 | 2 | 4 |
| 9 | 2 | 4 |
| 11 | 2 | 4 |
| 12 | 1 | 2 |
| 13 | 1 | 2 |
| 14 | 2 | 4 |
| 15 | 2 | 4 |
| 16 | 2 | 4 |
| 18 | 1 | 2 |
| 20 | 3 | 6 |
| 21 | 1 | 2 |
| 22 | 2 | 4 |
| 24 | 2 | 4 |
| 25 | 2 | 4 |
| 27 | 1 | 2 |
| 28 | 1 | 2 |
| 29 | 1 | 2 |
| 40 | 1 | 2 |
| 48 | 1 | 2 |
| Total | 50 | 100 |

The frequency percentages appear in the right-hand column conveniently under the heading percent. We see that newspapers with 0 articles make up 2%, newspapers with 1 article up 2%, newspapers with 2 articles make up 4%, etc. Notice that at the bottom of the table, there is a row titled Total that includes the total number of observations and the combined percentage (which should always be 100%).

Let's look at our recoded version (totalcat) with frequency percentages.

```
freq(vfraud$totalcat, plot=FALSE)
```

|   | Frequency | Percent |
|---|---|---|
| 1 | 24 | 48 |
| 2 | 11 | 22 |
| 3 | 13 | 26 |
| 5 | 2 | 4 |
| Total | 50 | 100 |

We see that 48% of newspapers had between 0 and 9 articles, 22% had between 11 and 19 articles, 26% had between 20 and 29 articles, and 4% had between 40 and 49 articles.