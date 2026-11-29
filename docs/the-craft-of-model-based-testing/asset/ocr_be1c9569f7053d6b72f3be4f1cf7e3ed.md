# Table 16.12 (Continued) Sixty-Four (Reorganized) Generated Insurance Problem Test Cases

| Test Case | Age | Claims | goodStudent | nonDrinker | Approved? | Premium |
|---|---|---|---|---|---|---|
| 55 | 44 | 1 to 3 | T | F | | $350 |
| 59 | 44 | 1 to 3 | T | T | | $275 |
| 56 | 44 | 4 to 10 | F | F | | $600 |
| 60 | 44 | 4 to 10 | F | T | | $525 |
| 61 | 44 | 4 to 10 | T | F | | $550 |
| 64 | 44 | 4 to 10 | T | T | | $475 |
| 3 | 77 | 0 | T | T | | $235 |
| 15 | 77 | 0 | F | T | | $285 |
| 16 | 77 | 0 | T | F | | $310 |
| 47 | 77 | 0 | F | F | | $360 |
| 1 | 77 | 1 to 3 | F | T | | $385 |
| 2 | 77 | 1 to 3 | T | F | | $410 |
| 18 | 77 | 1 to 3 | T | T | | $335 |
| 48 | 77 | 1 to 3 | F | F | | $460 |
| 4 | 77 | 4 to 10 | T | T | | $535 |
| 57 | 77 | 4 to 10 | F | F | | $660 |
| 62 | 77 | 4 to 10 | F | T | | $585 |
| 63 | 77 | 4 to 10 | T | F | | $610 |

# 16.3 Garage Door Controller Results

The Conformiq Designer tool was used on the Garage Door Controller problem. The first two steps were to create a UML state machine diagram (Figure 16.4) and to complement CQA files (Conformiq's UML action language which is based on Java) to define the interfaces available for testing (system.cqa), methods called from the statechart (GarageDoorController.cqa), as well as the instantiation of the model component (main.cqa) (Figure 16.4).