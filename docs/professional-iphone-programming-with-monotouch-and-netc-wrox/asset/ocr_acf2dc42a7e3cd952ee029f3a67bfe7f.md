The Person event argument is populated with the selected person. If the user selects Cancel, a Cancelled event will be fired. See Listing 11-6 for an example on how to instantiate the picker controller and how to handle the events just mentioned.

# LISTING 11-6: Using the people picker navigation controller

```
var pppc = new ABPeoplePickerNavigationController();
pppc.Cancelled += delegate(object sender, EventArgs e) {
    Console.WriteLine("Picker cancelled");
    navigationController.DismissModalViewControllerAnimated(true);
};

pppc.SelectPerson += delegate(object sender,
    ABPeoplePickerSelectPersonEventArgs e) {
    // Uncomment to allow Picker
    // e.Continue = true; to show Person View Controller
    Console.WriteLine("Selected * " + e.Person.FirstName);
    if (e.Continue)
        navigationController.DismissModalViewControllerAnimated(true);
};

navigationController.PresentModalViewController(pppc, true);
```

In Listing 11-6, you first create a new instance of the ABPeoplePickerNavigationController. This creates your view controller that you can then present using the navigation controller (see the last line). Since you want to handle how a cancelled event or a select person event happens, you create delegate methods on the events. The cancelled event simply uses the navigation controller and dismisses the view controller you originally passed to it. This acts as if the picker was closed. The select person event will want to handle the selected person before it closes the picker, so again you create a delegate method for it to handle this event.

# ABNewPersonViewController

As you would expect from the view controller name, the ABNewPersonViewController is what you would use if you want the user to create a new person to add into the Address Book. The view controller provides the same view that you would see in the Contacts app (see Figure 11-7).

Because all you can do with the new person view controller is add a new person, there is only one event named NewPersonComplete. In the event arguments, it returns whether or not there a person was added through the Completed property. If Completed is true, the Person property is filled with the person who was just added to the Address Book. An example of how to use the new person view controller is shown in Listing 11-7.

# LISTING 11-7: Using the new person view controller

```
var pvc = new ABNewPersonViewController();
pvc.NewPersonComplete += delegate(object sender,
    ABNewPersonCompleteEventArgs e) {
    if (e.Completed)
```