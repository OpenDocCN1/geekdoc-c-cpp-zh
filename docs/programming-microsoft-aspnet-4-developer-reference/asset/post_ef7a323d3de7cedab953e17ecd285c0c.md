
In a Web site project, the personalization data of a page is available only on demand—precisely, the first time you access the profile object.

Let's consider some sample code that illustrates the power of the user profile API.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_318_0.png)

## User Profiles in Action

Suppose you have a page that displays information according to user preferences. You should use the user profile API only to store preferences, not to store sensitive data. Losing the profile information should never cause the user any loss of money or serious inconvenience. Here's the code you might have at the startup of the page request. The page first grabs in some way some weather-related information and then displays it as configured by the user:

```
protected void Page_Load(Object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        var info = GrabWeatherInfo();
        DisplayData(info);
    }
}

private static WeatherInfo GrabWeatherInfo()
{
    ...
}

private void DisplayData(WeatherInfo info)
{
    // Type-safe solution for Web Application projects
    // (reusing the YourApp.UserProfile wrapper class discussed earlier)

    // Get profile information from the underlying repository
    var profile = YourApp.UserProfile.GetUserProfile();

    // Metric system
    var speedFormat = "{0} mph";
    if (profile.UseEuroMetricSystem)
        speedFormat = "{0} km/h";
    var speedText = String.Format(speedFormat, info.WindSpeed);

// Temperature
var tempText = String.Format("{0} {1}", info.Temperature, profile.TempSystem);
lblWindSpeed.Text = speedText;
lblTemperature.Text = tempText;

// The sample page also displays a panel for users to change settings.
// Display current settings through the edit panel as well.
chkEuroMetric.Checked = profile.UseEuroMetricSystem;
rdlTempSystem.SelectedIndex = (profile.TempSystem == "F" ? 0 : 1);
}
```

The output of the page can change depending on the settings entered by individual users.

Figure 7-7 shows what the same page might look like for distinct users.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_319_0.png)

FIGURE 7-7 Different settings for different users.

If anonymous access is permitted, any unauthenticated user is treated as the same one—meaning that all anonymous users share the same settings and any change in the settings of one user affects all the others. (Most of the time, though, sites where profiles are fundamental just don't allow anonymous access.)

How do you change settings? Here's the code you can associate with the Save button you see in Figure 7-7:

```
protected void Button1_Click(Object sender, EventArgs e)
{
    // Retrieve and update the profile for the current user
    var profile = YourApp.UserProfile.GetUserProfile();
    profile.UseEuroMetricSystem = chkEuroMetric.Checked;
    profile.TempSetting = rdlTempSystem.SelectedItem.Value;

    // Persist settings for the current user
    profile.Save();

    // Refresh the page to ensure changes are immediately visible
    Response.Redirect("/profile.aspx");
}
```

The Redirect call is not strictly required; however, if it's omitted, it won't give the user an immediate experience based on the changes entered. If you omit the redirect, the changes (which are stored in the repository, anyway) will be visible only upon the next request.

## Personalization Events

As mentioned, the personalization data is added to the HTTP context of a request before the request begins its processing route. But which system component is in charge of loading personalization data? ASP.NET employs an HTTP module for this purpose named ProfileModule.

The module attaches itself to a couple of HTTP events and gets involved after a request has been authorized and when the request is about to end. If the personalization feature is off, the module returns immediately. Otherwise, it fires the Personalize event to the application and then loads personalization data from the current user profile. When the Personalize event fires, the personalization data hasn't been loaded yet. Handlers for events fired by an HTTP module must be written to the global.asax file.

```
void Profile_Personalize(object sender, ProfileEventArgs e)
{
    ProfileCommon profile = null;

    // Exit if it is the anonymous user
    if (User == null) return;

    // Determine the profile based on the role. The profile database
    // contains a specific entry for a given role.
if (User.IsInRole("Administrators"))
    profile = (ProfileCommon) ProfileBase.Create("Administrator");
else if (User.IsInRole("Users"))
    profile = (ProfileCommon) ProfileBase.Create("User");
else if (User.IsInRole("Guests"))
    profile = (ProfileCommon) ProfileBase.Create("Guest");
// Make the HTTP profile module use THIS profile object
if (profile != null)
    e.Profile = profile;
}
```

The personalization layer is not necessarily there for the end user's amusement. You should look at it as a general-purpose tool to carry user-specific information. User-specific information, though, indicates information that applies to the user, not necessarily information entered by the user.

The personalization layer employs the identity of the current user as an index to retrieve the proper set of data, but what about roles? What if you have hundreds of users with different names but who share the same set of profile data (such as menu items, links, and UI settings)? Maintaining hundreds of nearly identical database entries is out of the question. But the standard profile engine doesn't know how to handle roles. That's why you sometimes need to handle the Personalize event or perhaps roll your own profile provider.

The code shown previously overrides the process that creates the user profile object and ensures that the returned object is filled with user-specific information accessed through the user role. The static method Create on the ProfileBase class takes the user name and creates an instance of the profile object specific to that user. ProfileCommon is the common name of the dynamically created class that contains the user profile.

The handler of the Personalize event receives data through the ProfileEventArgs class. The class has a read-write member named Profile. When the event handler returns, the profile HTTP module checks this member. If it is null, the module proceeds as usual and creates a profile object based on the user's identity. If not, it simply binds the current value of the Profile member as the profile object of the page.

## Migrating Anonymous Data

As mentioned, anonymous users can store and retrieve settings that are persisted using an anonymous unique ID. However, if at a certain point a hitherto anonymous user decides to create an account with the Web site, you might need to migrate to her account all the settings that she made as an anonymous user. This migration doesn't occur automatically.

When a user who has been using your application anonymously logs in, the personalization module fires an event—MigrateAnonymous. Properly handled, this global event allows you to import anonymous settings into the profile of an authenticated user. The following pseudocode demonstrates how to handle the migration of an anonymous profile.

```
void Profile_MigrateAnonymous(object sender, ProfileMigrateEventArgs e)
{
    // Load the profile of the anonymous user
    ProfileCommon anonProfile;
    anonProfile = Profile.GetProfile(e.AnonymousId);

    // Migrate the properties to the new profile
    Profile.UseEuroMetricSystem = anonProfile.UseEuroMetricSystem;
    ...
}
```

You get the profile for the anonymous user and extract the value of any property you want to import. Next you copy the value to the profile of the currently logged-on user.

## Profile Providers

In ASP.NET, the profile API is composed of two distinct elements: the access layer and the storage layer.

The access layer provides a strongly typed model to get and set property values and also manages user identities. It guarantees that the data is retrieved and stored on behalf of the currently logged-on user.

The second element of the profile system is data storage. The system uses ad hoc providers to perform any tasks involved with the storage and retrieval of values. ASP.NET comes with a profile provider that uses SQL Server Express as the data engine. If necessary, you can also write custom providers. The profile provider writes profile data into the storage medium of choice and is responsible for the final schema of the data.

> Important In ASP.NET, a provider is defined as a pluggable component that extends or replaces some system functionality. The profile provider is just one implementation of the ASP.NET provider model. Other examples of providers are the membership provider and role manager provider, both of which will be discussed later in the book. At its core, the provider infrastructure allows customers to change the underlying implementation of some out-of-the-box system functionalities while keeping the top-level interface intact. Providers are relatively simple components with as few methods and properties as possible. Only one instance of the provider exists per application domain.

## Configuring Profile Providers

All features, such as user profiling, that have providers should have a default provider. Normally, the default provider is indicated via a defaultProvider attribute in the section of the
