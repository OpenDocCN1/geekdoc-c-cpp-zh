of a person presents a modal view controller, when the user decides to either cancel the creation or does go through and create a person, after you have dealt with their choice, you want to dismiss the modal view controller so it returns back to the unknown person view controller.

# # Handling the Selection of Properties

On most of the views in the last few code samples, notice some of the properties (such as telephone number or e-mail address) are selectable, but when they are selected, nothing happens. This is because you need to decide whether or not the default action for the property (such as selecting a phone number would start dialing it) should happen. On the view controllers that allow you to handle this, you see a PerformDefaultAction event. The event arguments for this event include a property called ShouldPerformDefaultAction. To allow the default action to happen, you simply set the property to true. Along with a few other properties in the event arguments, the property that was selected is also passed in. This means you can optionally let only certain types of properties perform their default action. This is useful, for example, if you don't want your application quitting from someone clicking a telephone number but you want to provide the in-app mail functionality. Listing 11-9 shows an example of achieving this.

# ## LISTING 11-9: Handling default actions

```
```objc
// Example for ABPersonViewController
personvc.PerformDefaultAction += delegate(object sender,
    ABPersonViewPerformDefaultActionEventArgs e) {
    // Only allow E-mails to be clickable
    if(e.Property == ABPersonProperty.Email)
    {
        if (MFMailComposeViewController.CanSendMail)
        {
            var email = e.Person.GetEmails()[e.Identifier.Value];
            var mail = new MFMailComposeViewController ();
            mail.SetToRecipients(new []{ email.Value });
            mail.Finished += delegate {
                personvc.DismissModalViewControllerAnimated(true);
            };
            personvc.PresentModalViewController(mail, true);
        }
        else
            e.ShouldPerformDefaultAction = true;
    }
};
```
```

> > Make sure you have a contact with the name “Example” in your address book that also has an e-mail address so that this example works.

Listing 11-9 shows how you would go about creating a default action when tapping a property on a person view controller. The ABPersonViewPerformDefaultActionEventArgs event argument has a