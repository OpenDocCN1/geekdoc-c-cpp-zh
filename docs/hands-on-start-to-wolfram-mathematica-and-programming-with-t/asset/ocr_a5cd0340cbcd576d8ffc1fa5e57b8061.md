The output shows that at least one of the values is missing for a person's age. Missing values can be eliminated immediately by using the DeleteMissing command.

```
DeleteMissing[titanic[All, "age"]]
```

| 29 | 1 | 2 | 30 | 25 | 48 |
|---|---|---|---|---|---|
| 63 | 39 | 53 | 71 | 47 | 18 |
| 24 | 26 | 80 | 24 | 50 | 32 |
| 36 | 37 | 47 | 26 | 42 | 29 |
| 25 | 25 | 19 | 35 | 28 | 45 |
| 40 | 30 | 58 | 42 | 45 | 22 |
| 41 | 48 | 44 | 59 | 60 | 41 |
| 45 | 42 | 53 | 36 | 58 | 33 |
| 28 | 17 | 11 | 14 | 36 | 36 |
| 49 | 36 | 76 | 46 | 47 | 27 |
| 33 | 36 | 30 | 45 | 27 | 26 |
| 22 | 47 | 39 | 37 | 64 | 55 |
| 70 | 36 | 64 | 39 | 38 | 51 |
| 27 | 33 | 31 | 27 | 31 | 17 |
| 53 | 4 | 54 | 50 | 27 | 48 |
| 48 | 49 | 39 | 23 | 38 | 54 |
| 36 | 36 | 30 | 24 | 28 | 23 |
| 19 | 64 | 60 | 30 | 50 | 43 |
| 22 | 60 | 48 | 37 | 35 | 47 |
| 35 | 22 | 45 | 24 | 49 | 71 |

Once values are extracted from an association, they can be used with other commands. Here, Mean is used to find the average age of passengers on the Titanic.

```
N[Mean[DeleteMissing[titanic[All, "age"]]]]
```

29.9006