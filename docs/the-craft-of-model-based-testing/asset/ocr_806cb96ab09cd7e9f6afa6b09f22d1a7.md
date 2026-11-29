# Table 14.1 Concrete Test Cases Published by Yest

| Test Case | Age | Claims | goodStudent | nonDrinker | Expected Premium |
|---|---|---|---|---|---|
| 1 | <16 | Any | - | - | Not eligible |
| | Actions | | | | Expected results |
| | Enter client age: 14 | | | | The client is not eligible |
| | Enter client at fault claims: 1 | | | | - |
| | Validate entry | | | | Expected results |
| 2 | >90 | Any | - | - | Not eligible |
| | Actions | | | | Expected results |
| | Enter client age: 98 | | | | The client is not eligible |
| | Enter client at fault claims: 5 | | | | - |
| | Validate entry | | | | Expected results |
| 3 | Any between 16 and 90 | >10 | - | - | Not eligible |
| | Actions | | | | Expected results |
| | Enter client age: 37 | | | | The client is not eligible |
| | Enter client at fault claims: 18 | | | | - |
| | Validate entry | | | | Expected results |