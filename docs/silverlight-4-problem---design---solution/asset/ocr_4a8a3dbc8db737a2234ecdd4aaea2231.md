As far as roles go in the site, there will really be only two possible roles for now. All users will belong to the User role when an account is created. In addition, the site administrator will be added to the Admin role, which could be used in the future to handle user administration tasks.

Although you will be creating a custom profile provider, there is really only one property that will be available from the provider at this point, and that is the CurrentTheme. The standard mechanism for profile storage in traditional ASP.NET websites is to include all of the profile properties in an XML-based string in the database. I have gone with a slightly different route here by creating a profile table where each profile property is a separate column in the table. By doing this, you can minimize the space required by the profile, eliminating the overhead of additional XML tags.

# User Interface Code Behind

The user registration page has one event handler that will need to be implemented and that is for the actual registration button click. In this handler, you will need to validate all the collected information and create a new user account in the database with the supplied values. Any errors that occur during this process should be presented to the user. Although you could redirect the user back to the main home page upon successful registration, I find it more useful to just log the user into the system at that point and move them forward to the dashboard page. No need to force the user to take an additional login step in order to proceed if it can be avoided.

# Login Control

Although technically part of the home page, I decided it would be best to discuss the login control as a separate feature. Any time there is a standalone control required during the development of FitnessTrackerPlus, I will try to discuss that control as a feature in of itself. The login control will be located in the banner area of the home page and will provide the necessary functionality for users to log in to the site.

# User Interface

Not much is required in the design of the login control's user interface. You will need an area for the user to enter his or her e-mail address as well as a password. If a user enters incorrect login information, the error should be displayed below the control in red so that it stands out as an error. Whenever possible, you should attempt to provide a meaningful error message to the user on a failed login.

# Database, Data Access

No additional tables are required for the login control as it will simply make use of the existing tables created for the user registration page. In fact, the only table that the login control actually will require is the users table, which contains the e-mail address and encrypted password. As far as the data access layer, the login control should be able to make use of any classes created for the user registration page.

# Business Logic

Because the login control is a completely separate control from the home page, it will need a way to communicate with the parent control. The best way to provide this functionality is through the use