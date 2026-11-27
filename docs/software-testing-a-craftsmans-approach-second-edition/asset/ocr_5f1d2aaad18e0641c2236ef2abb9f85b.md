![](bbox=[0.16, 0.07, 0.84, 0.56])

Figure 11.1 Traditional triangle program graph.

# Table 11.2 Path Coverage of Nominal Values

| Case | a | b | c | Expected Output | Path |
|---|---|---|---|---|---|
| 1 | 100 | 100 | 1 | Isosceles | p6 |
| 2 | 100 | 100 | 2 | Isosceles | p6 |
| 3 | 100 | 100 | 100 | Equilateral | p1 |
| 4 | 100 | 100 | 199 | Isosceles | p6 |
| 5 | 100 | 100 | 200 | Not a Triangle | p7 |
| 6 | 100 | 1 | 100 | Isosceles | p4 |
| 7 | 100 | 2 | 100 | Isosceles | p4 |
| 8 | 100 | 100 | 100 | Equilateral | p1 |
| 9 | 100 | 199 | 100 | Isosceles | p4 |
| 10 | 100 | 200 | 100 | Not a Triangle | p5 |
| 11 | 1 | 100 | 100 | Isosceles | p2 |
| 12 | 2 | 100 | 100 | Isosceles | p2 |
| 13 | 100 | 100 | 100 | Equilateral | p1 |
| 14 | 199 | 100 | 100 | Isosceles | p2 |
| 15 | 200 | 100 | 100 | Not a Triangle | p3 |