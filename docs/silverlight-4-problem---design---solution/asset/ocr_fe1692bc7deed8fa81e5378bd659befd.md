+   > There should be three major types of exercises: Cardio, Weight Training, and Activity.
+   > All exercises should fall under one of those major categories.
+   > Weight training exercises should be grouped in the log according to the associated muscle type.
+   > Users should be able to select exercises by first selecting an exercise type filter, followed by the list of exercises themselves.
+   > As soon as a selection is made, a new exercise log entry should be created containing the selected exercise.
+   > Users should be able to create custom exercises when they cannot find an appropriate match in the default list of exercises.
+   > Users will need the ability to view past, present, and future log entries.
+   > Users should be able to create, read, update, and delete any log entries.
+   > Once again, users should have access to a right-click menu in order to delete selected entries.

It shouldn't be much of a surprise that many of the requirements listed match the ones created during the food log design. Users will still need the same basic data entry functions that were designed in the food log and, in fact, you should expect to see similar requirements in the coverage of the measurements log next chapter. Now that the requirements are complete, let's take a look at the most important component of this chapter, which of course is the exercise log page.

# Exercise Log

Thanks to the user story created, you now have a complete list of requirements to base the design off of. The design discussion will begin as usual with a look at the proposed user interface for the exercise log page. Remember, above all, that the goal of this page is to provide a quick and painless data entry experience for your users, so you need to make sure to choose the right Silverlight controls for the job.

# User Interface

The user interface for the exercise log page will be strikingly similar to the food log page. As in the food log page, newly created entries should appear in a dataGrid control. In addition to this, you will also need to provide a way for users to browse for exercises by exercise type and potentially muscle group. The design is calling for a cascading ComboBox type of solution similar to the ones found on automobile sites such as Kelly Blue Book or CarMax. These solutions involve ComboBox controls where the contents depend on the previously made selection. For example, you will provide a ComboBox for choosing one of the available exercise types such as cardio, weight training, or activities. If the user selects cardio or activities, then the next ComboBox will be filled with exercises that belong to the selected exercise type. If the user selects weight training, you will need to dynamically display an additional ComboBox so that the users can filter the exercise list based on a selected muscle group. In addition to the ComboBox controls, you will need to add a Button control alongside the ComboBox controls that will display a custom exercise creation form. This will be done in case