```
// Temperature
var tempText = String.Format("{0} {1}", info.Temperature, profile.TempSystem);
lblWindSpeed.Text = speedText;
lblTemperature.Text = tempText;

// The sample page also displays a panel for users to change settings.
// Display current settings through the edit panel as well.
chkEuroMetric.Checked = profile.UseEuroMetricSystem;
rdlTempSystem.SelectedIndex = (profile.TempSystem == "F" ? 0 : 1);
}
```

The output of the page can change depending on the settings entered by individual users.

Figure 7-7 shows what the same page might look like for distinct users.

![](bbox=[0.19, 0.29, 0.87, 0.91])

FIGURE 7-7 Different settings for different users.