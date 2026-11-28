# Facebook, Google, and Microsoft Live Authentication

Asking a user who visits your site to create a new username and password is one of those annoying steps you often force first-time visitors into. Luckily, a software company called RPXNow is making it easier for you. It allows you to register new users on your site using one of their existing accounts at a major provider like Google, Facebook, and Microsoft Live. Best of all, RPXNow provides this for free, along with commercial support if you need it.

To get started, download the open source rpxlib project from Google Code.* It’s a simple set of steps to add a custom provider to your IoC container. In no time you’ll have people registering using their Facebook accounts. RPXNow also supports Google, Microsoft Live, Twitter, Yahoo, MySpaceID, OpenID, AOL, VeriSign, and myOpenID.

* http://code.google.com/p/rpxlib/wiki/GettingStartedWithMVC

Download security/ErrorHandlingAndLogging/NHibernateMembershipProvider.cs

```
public class NHibernateMembershipProvider : MembershipProvider
{
    private UserRepository userRepository;

    public NHibernateMembershipProvider()
    {
        userRepository = new UserRepository();
    }

    public NHibernateMembershipProvider(UserRepository userRepository)
    {
        this.userRepository = userRepository;
    }

    public override MembershipUser CreateUser(
        string username, string password,
        string email, string passwordQuestion,
        string passwordAnswer, bool isApproved,
        Object providerUserKey,
        out MembershipCreateStatus status)
    {
        userRepository.Create(username, password, email);
        status = status.Success;
```