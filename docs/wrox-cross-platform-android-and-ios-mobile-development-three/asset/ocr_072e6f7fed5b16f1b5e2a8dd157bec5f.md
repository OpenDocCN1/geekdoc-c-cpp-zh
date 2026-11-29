![](bbox=[0.11, 0.09, 0.4, 0.41])

![](bbox=[0.44, 0.09, 0.73, 0.41])

# FIGURE 11-4

# FIGURE 11-5

# LISTING 11-5: Adding a person view controller

```
var adBook = new ABAddressBook();
var personvc = new ABPersonViewController();
personvc.DisplayedPerson = adBook.GetPeopleWithName("Example")[0];
personvc.AllowsEditing = true;
navigationController.PushViewController(personvc, true);
```

> The Address Book object is only used to populate the displayed person and not needed to use the person view controller. Make sure you add in a contact with the name “Example” for the example to work.

# ABPeoplePickerNavigationController

To allow users to select a particular person from a list of all their contacts, you use the ABPeoplePickerNavigationController. The picker is generally used as a modal view and not pushed onto a navigation controller. When the view is loaded, you are presented with a list of all users, similar to that list shown in the Contacts applications (see Figure 11-6). With the picker, you have two options when handling the user selecting a contact.

+   If you want to handle the picker the automated way and continue to a person view controller, you set the event argument Continue to true in the SelectPerson event callback.

+   By default, Continue is set to false and it will leave you to handle the action once a person is selected.