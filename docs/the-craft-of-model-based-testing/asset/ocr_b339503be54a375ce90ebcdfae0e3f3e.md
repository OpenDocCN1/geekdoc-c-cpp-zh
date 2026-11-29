![](bbox=[0.13, 0.11, 0.86, 0.24])

# Figure 6.3 E/R model of an EDPN database.

As was the case for ordinary Petri nets, the information in this populated EDPN database is both necessary and sufficient to recreate (except for spatial placement) the EDPN in Figure 6.2. The populated entities and relations in the database for Figure 6.2 are given in Tables 6.2 through 6.4.

# Table 6.2 Populated EDPN Place and Transition Entities for Figure 6.2

| Place (State) | Name | Tokens | Transition | Name |
| :--- | :--- | :--- | :--- | :--- |
| d1 | Lever at INT | 0 | s1 | Transition INT to LOW |
| d2 | Lever at LOW | 0 | s2 | Transition LOW to HIGH |
| d3 | Lever at HIGH | 0 | s3 | Transition HIGH to LOW |
| | | | s4 | Transition LOW to INT |

# Table 6.3 Populated EDPN Event Entities for Figure 6.2

| Event | Name | Tokens | Event | Name | Tokens |
| :--- | :--- | :--- | :--- | :--- | :--- |
| p1 | Move lever up one position | 0 | p3 | Deliver 30 w.p.s. | 0 |
| p2 | Move lever down one position | 0 | p3 | Deliver 60 w.p.s. | 0 |