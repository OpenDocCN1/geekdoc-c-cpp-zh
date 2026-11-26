```
if (LoginComplete != null)
    LoginComplete(this, null));

// Clearing the error text here prevents the login failed
// message from being displayed again if the user did fail
// a login attempt and then eventually succeeded.

// Without doing this after the user logs out the previous
// error message would still be visible on the home page

    LoginError.Text = "";
}
else
    LoginError.Text = "Login Failed: Please check your email
address and password.";
}
else
{
    LoginError.Text = "Login Failed: Please check your email address
and password.";
    result.MarkErrorAsHandled();
}
}
```

Code snippet Login.xaml.cs

Running the application at this point will provide you with a working login control and user registration page. This thing is starting to feel a little bit more like a real site now. There is, however, still the issue of what the user sees after a successful login.

# Dashboard

The dashboard is the page that the user will interact with upon a successful login to the site. You will see the full design and implementation of this page in the next chapter, but for now you still will need to create it so that you have somewhere to navigate to after a successful login.

# User Interface, Database, Data Access, Business Logic

You will be creating the entire user interface for the next chapter so I won't be covering any database, data access, or business logic here. All you need to do for now is ensure that the page exists in the Views folder by adding a new Silverlight navigation page to the Views folder and calling it Dashboard.xaml. The only item currently in the user interface is a single button that performs logout functionality and sends the user back to the main home page.

# User Interface Code Behind

Not much is in the code behind right now for the dashboard other than an event handler for the logout button. In this event handler, you call the Logout method of the WCFContext.Current.Authentication object. Upon completion of this method, navigate back to the main home page. Listing 3-12 shows the current logic behind the dashboard page.