```
if(phones.Count > 0)
{
    foreach(var phone in phones)
    {
        Console.WriteLine("Phone Type " + phone.Label);
        Console.WriteLine("Phone Number " + phone.Value);
    }
}
var emails = person.GetEmails();
if(emails.Count > 0)
{
    foreach(var email in emails)
    {
        Console.WriteLine("E-mail Type " + email.Label);
        Console.WriteLine("E-mail Address " + email.Value);
    }
}
```

You may have noticed while running through the example that labels come back as “_$!<Mobile>!$_” or “_$!<Home>!$_”, and this happens for all labels except for custom labels or the iPhone label. This is because the labels can be localized to the device’s current locale. To programmatically access this, you use the static method LocalizedLabel on ABAddressBook. By passing in the label that you get from the original label, you are returned the localized string label.

Accessing the Address Book programmatically can be useful for the most part, but to hand crank UI components on top of this takes a long time when you really just want the default behavior users expect from their iPhones. Fortunately Monotouch.AddressBookUI has this covered and provides a few helpful view controllers to make this interaction easier.

The four classes that provide this functionality are ABPersonViewController, ABPeoplePickerNavigationController, ABNewPersonViewController, and ABUnknownPersonViewController.

> All the views but the ABPeoplePickerNavigationController need to be used with a navigation controller; otherwise they do not work properly.

# ABPersonViewController

The ABPersonViewController is a view controller that provides the ability to display and edit a single Address Book contact. Figure 11-4 shows how a default person view would look, and Figure 11-5 shows the edit view. By default, editing is not enabled, but you can enable it by setting AllowEditing to true. The DisplayedPerson property requires an ABPerson variable and sets the view controller to display this person. Listing 11-5 shows how you would use this view controller. Make sure you have a person with “Example” in their name for the sample to work.