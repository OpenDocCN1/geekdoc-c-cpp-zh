
```csharp
try
{
    // Check for valid email address
    if (String.IsNullOrEmpty(email))
        throw new MembershipException(MembershipCreateStatus.InvalidEmail);

    // Check to see if this email address already exists
    if (!String.IsNullOrEmpty(GetUserNameByEmail(email)))
        throw new MembershipException(MembershipCreateStatus.DuplicateEmail);

    // Check to see if this user already exists
    if (GetUser(email, false) != null)
        throw new MembershipException(MembershipCreateStatus.DuplicateUserName);

    // Check password length
    if (String.IsNullOrEmpty(password) || password.Length < minRequiredPasswordLength)
        throw new MembershipException(MembershipCreateStatus.InvalidPassword);

    // Check security question and answer
    if (String.IsNullOrEmpty(passwordQuestion))
        throw new MembershipException(MembershipCreateStatus.InvalidQuestion);

    if (String.IsNullOrEmpty(passwordAnswer))
        throw new MembershipException(MembershipCreateStatus.InvalidAnswer);

    // At this point all validation checks have passed so create a
    // new user object
    // and ensure that the password is encrypted using one-way SHA1
    // encryption
    UserInformation newUser = new UserInformation
    {
        email_address = email,
        password = FormsAuthentication.HashPasswordForStoringInConfigFile(password, "SHA1"),
        locked = false,
        create_date = DateTime.Now,
        account_type = (int)AccountTypes.BASIC,
        security_question = passwordQuestion,
        security_answer = FormsAuthentication.HashPasswordForStoringInConfigFile(passwordAnswer, "SHA1")
    };

    context.UserInformations.InsertOnSubmit(newUser);
}
context.SubmitChanges();

// Update the username to reflect the first part of email address and
// current id
// This username is only going to be used in the forums and to create a
// friendly url to a public journal

newUser.userName = String.Format("{0}({1})", newUser.email_address.Substring(0, newUser.email_address.IndexOf("@")),
    newUser.id.ToString());

context.SubmitChanges();

// Before leaving we still need to add the user to the site user role
Roles.AddUserToRole(newUser.email_address, "user");

// Finally create a profile entry for the new user with a default
// theme selection
userProfile.Profiles.Add(new Profile { current_theme = "ShinyBlue",
    user_id = newUser.id });
context.SubmitChanges();

status = MembershipCreateStatus.Success;
return newUser;
}
catch (MembershipException ex)
{
    status = ex.status;
}
catch (Exception)
{
    status = MembershipCreateStatus.ProviderError;
}

return null;
}
```

### Code snippet MembershipProvider.cs

One other thing to notice in the previous code is the use of the HashPasswordForStoringInConfigFile method. This utility function, available in the FormsAuthentication class, provides an easy way to generate the SHA1 one-way encrypted password that the design calls for.

Once you provide the capability to create new users in the MembershipProvider, you then need to override the ValidateUser method to ensure that the login works correctly with the e-mail address as opposed to the username. In the following code, a LINQ query validates the e-mail address being passed in along with the password. Once again, the HashPasswordForStoringInConfigFile helper method compares the plain-text password being passed in with the hashed password that is actually stored in the database.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_148_0.png)

```csharp
public override bool ValidateUser(string username, string password)
{
    try
    {
        UserInformation currentUser = context.UserInformations.Where(e =>
            e.email_address == username &&
            e.password == FormsAuthentication.HashPasswordForStoringInConfigFile(password,
            "SHA1") && e.disabled == false).SingleOrDefault();
        if (currentUser == null)
            return true;
    }
    catch (Exception)
    {
    }
    return false;
}
```

### Code snippet MembershipProvider.cs

One nice thing about making use of the WCF RIA Services AuthenticationService is that it internally calls your custom implementation of ValidateUser when authenticating users. It does this with no additional work on your part other than letting the ASP.NET engine know about your custom provider in the web.config Membership section.

## FitnessTrackerPlus RoleProvider

FitnessTrackerPlus will have two roles available to start with: admin and user. Every user that visits the user registration page will be added to the user role. Later on, you may decide to add some kind of administrator page that helps you to manage existing users. In that case, you want to restrict access to such a page as well as any services to the admin role only. The included FitnessTrackerPlus database already has one admin account created and all the default foods, exercises, and measurements are linked to this account. As was the case with the custom Membership provider, the FitnessTrackerPlus RoleProvider class must inherit from a base class in the System.Web.Security namespace. In this case, it is called, incredibly enough, RoleProvider.

Just as you did with the MembershipProvider, you need to configure the ASP.NET runtime to make use of your custom role provider by updating the web.config file and pointing it to your custom RoleProvider class. The following code shows the necessary additions to the web.config file that point the ASP.NET runtime to the FitnessTrackerPlus.Web.Providers.RoleProvider class:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_148_1.png)

```xml
<roleManager enabled="true" defaultProvider="FitnessTrackerPlusRoleProvider">
    <providers>
        <clear />
        <add name="FitnessTrackerPlusRoleProvider"
            type="FitnessTrackerPlus.Web.Providers.RoleProvider" />
    </providers>
</roleManager>
```

### Code snippet web.config

There are several methods and properties that need to be implemented in the custom provider. However, you really want to concentrate on two important methods: GetRolesForUser and AddUsersToRoles. The first method is called when the AuthenticationService performs a valid login and requests any roles that the user belongs to. In the following code, you see that first UserInformation instance is retrieved for the user. Next, the UsersRoles association is loaded in the UserInformation instance. Once loaded, any roles that the user has been assigned to will be available in the UsersRoles property of the UserInformation object.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_149_0.png)

```csharp
public override string[] GetRolesForUser(string username)
{
    List<string> roles = new List<string>();
    try
    {
        UserInformation user = context.UserInformations.Where(e =>
            e.email_address == username).SingleOrDefault<UserInformation>();
        if (user != null)
        {
            // The only way to find out what roles have been assigned
            // to the user is to load the UsersRoles association
            user.UsersRoles.Load();
            // Once populated any roles that the user has been assigned
            // should be available in the UsersRoles property
            foreach (UsersRoles role in user.UsersRoles)
                roles.Add(role.RoleName);
        }
    }
    catch (Exception)
    {
    }
    return roles.ToArray();
}
```

### Code snippet RoleProvider.cs

You may remember the AddUsersToRoles method from the CreateUser implementation in the MembershipProvider. If not, all you need to know is that after a new user is created, he or she is added to the “user” role by means of this method. The following code shows how the implementation of this method makes use of the UserInformationService in order to insert a new record into the users_roles table. This provides the database link between users and roles.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_149_1.png)

```csharp
public override void AddUsersToRoles(string[] usernames, string[] roleNames)
{
    try
    {
        UserInformation userInformation = null;
```
