```
List<ExerciseLogEntry> entries = GetExerciseLogEntries(entry_date,
user_id).ToList();
DailyExerciseSummary summary = new DailyExerciseSummary
{
    total_calories = 0,
    calories_from_cardio = 0,
    calories_from_activities = 0,
    calories_from_weight_training = 0
};

if (entries.Count() > 0)
{
    summary.total_calories = entries.Sum(e => e.calories);

    if (summary.total_calories > 0)
    {
    summary.calories_from_cardio += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Cardio").Sum(e => e.calories);
    summary.calories_from_weight_training += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Weight Training").Sum(e => e.calories);
    summary.calories_from_activities += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Activities").Sum(e => e.calories);
    }
}
summary.entry_date = entry_date;
return summary;
```

Code snippet ExerciseService.cs

As you can see, there isn't much to the implementation other than getting the sum of the total calories burned from all of the exercise log entries. In addition, you are also totaling up all of the calories burned based on the type of exercise that was entered in the log. The user interface will use this to create the column chart and each exercise type will be represented by its own column.

# User Interface Code Behind

The ExerciseSummary control also implements the IDailySummary interface and that is where you will be placing all of the code. The ExerciseSummary doesn't require the extra workaround step that the FoodSummary control needed, so the implementation shown here in Listing 8-4 for the LoadSummary method uses less code.

# LISTING 8-4: ExerciseSummary.xaml.cs

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows.Controls;
```