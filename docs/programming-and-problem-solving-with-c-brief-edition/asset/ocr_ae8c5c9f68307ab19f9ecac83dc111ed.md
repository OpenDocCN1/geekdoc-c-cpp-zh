# Problem-Solving Case Study

| Ratio HDL/LDL | Interpretation |
|---|---|
| > 0.3 | Ratio is good |
| <= 0.3 | Ratio is not good |

Fortunately, you already have the BMI calculator that can simply be turned into a function with the food suggestions removed. What about blood pressure readings? Again, here is what you found on the Web concerning blood pressure readings:

| Systolic | Interpretation |
|---|---|
| < 120 | Optimal |
| < 130 | Normal |
| < 140 | Normal high |
| < 160 | Stage 1 hypertension |
| < 180 | Stage 2 hypertension |
| >= 180 | Stage 3 hypertension |
| Diastolic | Interpretation |
| < 80 | Optimal |
| < 85 | Normal |
| < 90 | High normal |
| < 100 | Stage 1 hypertension |
| < 110 | Stage 2 hypertension |
| >= 110 | Stage 3 hypertension |

```
Main
Open output file
If output file not opened okay
    Write error message
    Return 1
Get name
Evaluate cholesterol
Evaluate BMI
Evaluate blood pressure
Close output file
```

```
Get Name (Out: String function value)
Prompt for first name
Get first name
Prompt for last name
Get last name
Prompt for middle initial
Get middle initial
return first + "." + middle + "." + last
```