example, all rows from the *stock* table except the four shown in the example will pass the nonexistence test.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT   title, isbn, prodcode
FROM     bluesky.stock
WHERE    not exists (SELECT    *
                    FROM         bluesky.orders
                    WHERE    totalsale le 15000 and quantity > 100
                    AND      stock.prodcode = orders.prodcode);
```

| title | ISBN | prod Code |
|---|---|---|
| Democracy in America | 1-7890-1256-2 | 300289 |
| The Art of Computer Programming | 1-7890-1209-0 | 500120 |
| Introduction to Computer Science | 1-7890-3473-6 | 500890 |
| Computer: Beginners Guide | 1-7890-2829-9 | 500500 |
| Engineering Infrastructure Modeling | 1-7890-3245-8 | 200345 |
| Space Sciences | 1-7890-1290-2 | 200145 |
| Managing Water Resources | 1-7890-5698-5 | 200678 |
| Materials Science | 1-7890-1267-8 | 200507 |
| Risks in Life - & Gain or Loss? | 1-7890-4578-9 | 600123 |
| Greece and Beyond | 1-7890-2390-4 | 600451 |
| Mountaineering Skills | 1-7890-3278-4 | 600489 |
| The 10% Solution | 1-7890-4578-9 | 400457 |
| Medications and Maintenance | 1-7890-3467-1 | 400345 |
| Unconventional Treatments | 1-7890-7893-8 | 400102 |
| National Library of Medicine | 1-7890-3479-5 | 400178 |
| Book of Science and Nature | 1-7890-4567-3 | 100890 |
| Free Thinking in Mathematics | 1-7890-3478-7 | 100601 |
| Science and Technology | 1-7890-1280-5 | 100406 |

**Tip**: An asterisk can also be used in the SELECT clause of a subquery that is combined with the NOT EXISTS operator.