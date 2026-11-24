# Print Message Indicating Status

The problem doesn't say exactly what the message should be, other than reporting the status. Why not jazz up the output a little by printing an appropriate message along with the status.

| Status | Message |
| :--- | :--- |
| Underweight | Have a milk shake. |
| Normal | Have a glass of milk. |
| Overweight | Have a glass of iced tea. |
| Obese | See your doctor. |

```
Print "Your body mass index is ", bodyMassIndex, "."
Print "Interpretation and Instructions."
If bodyMassIndex < 20
    Print "Underweight: Have a milk shake."
ELSE If bodyMassIndex <= 25
    Print "Normal: Have a glass of milk."
ELSE If bodyMassIndex <= 30
    Print "Overweight: Have a glass of iced tea."
ELSE
    Print "Obese: See your doctor."
```

# MODULE STRUCTURE CHART

![](bbox=[0.03, 0.64, 0.78, 0.8])