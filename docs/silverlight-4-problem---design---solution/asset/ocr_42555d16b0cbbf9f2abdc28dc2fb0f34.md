```
Profile profile = GetProfile(context["UserName"] as string);
// If a profile was found then loop through all profile properties and
// assign appropriate values
if (profile != null)
{
    foreach (SettingsProperty property in collection)
    {
        SettingsPropertyValue propertyValue = new
        SettingsPropertyValue(property);
        switch (property.Name)
        {
            case "CurrentTheme":
                propertyValue.PropertyValue =
                profile.current_theme;
                break;
            case "AboutText":
                propertyValue.PropertyValue =
                profile.about_text;
                break;
            case "ShareJournal":
                propertyValue.PropertyValue =
                profile.share_journal;
                break;
            case "ShareFoods":
                propertyValue.PropertyValue =
                profile.share_foods;
                break;
            case "ShareExercises":
                propertyValue.PropertyValue =
                profile.share_exercises;
                break;
            case "ShareMeasurements":
                {
                propertyValue.PropertyValue =
                profile.share_measurements;
                break;
                }
            case "ShareImages":
                {
                propertyValue.PropertyValue =
                profile.share_images;
```