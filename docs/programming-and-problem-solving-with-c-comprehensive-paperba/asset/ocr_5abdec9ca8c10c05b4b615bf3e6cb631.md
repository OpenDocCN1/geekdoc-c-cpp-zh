# Problem-Solving Case Study

# Get Data

+   Prompt for weight
+   Read weight
+   Prompt for height
+   Read height

# Test Data

```
IF weight < 0 OR height < 0
   Set dataAreOk to false
ELSE
   Set dataAreOk to true
```

# Calculate BMI

```
Set bodyMassIndex to weight * 703 / (height * height)
Print Message Indicating Status
```

# Print Message Indicating Status

The problem doesn't say exactly what the message should be, other than reporting the status. Why not jazz up the output a little by printing an appropriate message along with the status.

| Status | Message |
|---|---|
| Underweight | Have a milk shake. |
| Normal | Have a glass of milk. |
| Overweight | Have a glass of iced tea. |
| Obese | See your doctor. |

```
Print "Your body mass index is ", bodyMassIndex, "."
Print "Interpretation and instructions."
If bodyMassIndex < 20
   Print "Underweight: Have a milk shake."
Else If bodyMassIndex <= 25
   Print "Normal: Have a glass of milk."
Else If bodyMassIndex <= 30
   Print "Overweight: Have a glass of iced tea."
Else
   Print "Obese: See your doctor."
```