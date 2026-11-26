
```
title.Text = "Important Site Announcement";
window.Title = title;
window.Content = announcementText;
window.Show();
}
}
```

## Fitness Summaries

The final requirement for this chapter was to fill the Dashboard control with daily summary controls that would display food, exercise, and measurement summaries. It's a little bit difficult to provide these summaries when you can't even log any foods, exercises, or measurements yet. At this point, you only need to worry about creating placeholders for these controls. You already have a spot for each of these on the Dashboard control. Now you simply need to create the following UserControls:

- FoodSummary
- ExerciseSummary
- MeasurementSummary

For organization, you should place them all under the Views/Dashboard path in the Silverlight project. With that complete, you can add instances of these controls in the Dashboard.xaml. In case you missed the declarations earlier in the chapter, here is the code again:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_212_0.png)

```
<fitnesstrackerplus:Announcements x:Name="Announcements"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="0" Grid.Column="0" />
<fitnesstrackerplus:MeasurementSummary x:Name="MeasurementSummary"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="1" Grid.Column="1" />
<fitnesstrackerplus:FoodSummary x:Name="FoodSummary"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="2" Grid.Column="0" />
<fitnesstrackerplus:ExerciseSummary x:Name="ExerciseSummary"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="2" Grid.Column="1" />
```

Code snippet Dashboard.xaml located in the FitnessTrackerPlus project

That is really all you have to worry about for now with regards to the fitness summary controls.

## SUMMARY

Well, that was a lot of information to digest. At this point, you have a fully working user home page complete with site announcements, navigation, account settings, and theme selection. Not too long now and FitnessTrackerPlus will really start to look like a fully functional site. With that, take a quick break, brew some coffee, and get ready for data entry. The next chapter is going to take some time to get through, but by the end you will have a fully operational food log page where you can add, edit, update, and delete food log entries.

## One More Slice Can't Hurt

### Creating the Food Log Page

Now that you have a working user registration and login system, it's time to start thinking about adding some of the main application features. This chapter is the first of three that will cover the various data entry aspects of the application. You'll really begin to see how the new WCF RIA Services Framework greatly enhances the developer experience when writing data entry applications. This chapter focuses on creating the nutrition log page. You will see how easy it is to create rich data entry forms for your users as well as how to take advantage of the powerful data binding functionality built in to the existing Silverlight data controls such as the DataGrid.

The fun doesn't stop there, however; you will also see how to make use of new Silverlight Toolkit controls such as the AutoCompleteBox and GlobalCalendar. The new GlobalCalendar control is particularly exciting in that it provides you with a mechanism to customize the style of various calendar days, a feature missing from the standard Calendar control. This may not seem very important now but you will soon see how this is a critical piece of the food log page, and it is only made possible by making use of this new enhancement.

### PROBLEM

It's been established that the bulk of the work required for this site will be geared around data entry. One of the biggest problems with any site that focuses on data entry is creating an interface that does not frustrate users and is conducive to getting the work done quickly. The data entry process must be painless to users or they will quickly leave the site and find another that is. Users of FitnessTrackerPlus are expected to come to the site on a daily basis to enter foods, exercises, and measurements. It is entirely possible that users will hit the site multiple times per day to perform the data entry, so they need to be able to achieve this quickly and efficiently. In the case of food entry, the site is providing users with an extensive database of existing foods and needs to provide the users with an efficient way to search that database. It is typical of many sites in this situation to provide a basic search box with pages upon pages of results that closely match the query term. Although this type of search mechanism would be sufficient for most sites, for FitnessTrackerPlus you need something better and more user-friendly. Users may want to add many different foods to their journal each day and requiring them to page through several pages of matching food results is not an efficient use of their time. Remember that it's not the actual data entry that is interesting to the user; it is the ability to view reviews, daily totals, and charts that gives the user value in this application. This problem will need some kind of resolution that combines both efficient searching of the database along with the ability to quickly add the matching result to the journal without paging through large result sets.

Despite providing a database of foods for the user to choose from, it is almost impossible to collect nutrition data for every possible food in existence. Because you can't know every possible food that users will want to include in their journal, you will need to provide the options for users to create custom foods. Of course, once these custom entries are created and stored in the database they should also be displayed along with existing database entries when users search for foods in the future.

The data entry process for the food log page will consist of users entering the first few characters of a food into a search box. As the users type, the code will query the database to find any relevant food matches. At some point, the query will return and the users will see a list of possible foods to select from. After the user makes a selection, a new entry will be added to the food log. In order to make the data entry efficient, you won't be requiring users to add additional information, such as serving size consumed. Instead, new food log entries will be created with default serving size information, and users can easily modify the default information after quickly adding all of their foods. Of course, if the users cannot find a sufficient match, then they will always have the option to create a custom food, which will be stored in the database and become available for future queries.

The final problem that you need to work out is how to allow users to access past and future food log entries. By adding the GlobalCalendar control to the log page, you should be able to capture any date selection event and reload all of the food log data for the selected date. By doing this, your users will be able to not only modify previous food log entries but also plan ahead and add entries to future days.

### DESIGN

For the design section in this chapter, I want to introduce you to another tool that can be helpful in gathering requirements—user stories. I have seen many instances of software being designed in which a list of requirements was drawn up without any attention being paid to how users would actually use the software. User stories are not a new invention—you may have heard of them being called *use cases* as well. This basically entails writing up small paragraphs that outline how a particular user or group of users will utilize a feature of the site. Typically, you pick a feature and write up several scenarios or stories that mimic the various actions that the user will perform. A well thought out story can really give you insight into what actions users might look to perform on the site and even suggest features that you may not have originally planned on but now seem crucial to ensuring the task outline in the story can be achieved.
