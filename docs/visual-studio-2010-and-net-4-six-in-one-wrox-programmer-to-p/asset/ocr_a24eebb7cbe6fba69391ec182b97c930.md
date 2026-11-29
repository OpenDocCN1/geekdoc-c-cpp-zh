These enhancements to WCF expanded the usability of WCF to include working with Ajax-enabled web applications, as well as providing diagnostic tools to help developers more quickly diagnose and resolve configuration and setup issues with their WCF services.

One great addition to WCF with the .NET 3.5 release was the addition of the UserNamePasswordValidator class contained in the System.IdentityModel.Selectors namespace. With this class, it is possible for developers to extend an implementation of this class to specify their own user-verification systems. The following example “WroxValidator” class validates that the calling user provided a username of user and a password of password1:

```
using System;
using System.IdentityModel.Selectors;
using System.IdentityModel.Tokens;
using System.ServiceModel;
namespace Wrox
{
    public class WroxValidator : UserNamePasswordValidator
    {
        public override void Validate(String userName, String password)
        {
            if (!userName.Equals("user") || !password.Equals("password1!"))
            {
                throw new SecurityTokenException("User Name and/or Password incorrect...");
            }
        }
    }
}
```

From a programming perspective, this is simple: Inherit from the UserNamePasswordValidator class and override the Validate method. The only note here is that, rather than having a Boolean return value, if a user fails validation, you must throw an exception. The proper exception type to throw is SecurityTokenException.

Once a custom validator has been configured, you can update the service behavior to require a service credential, and then specify your specific type for validation. Following is an example configuration that defines basic transport level security and utilizes the custom WroxValidator created previously:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.web>
<compilation debug="true" />
</system.web>
<system.serviceModel>
<services>
<bindings>
<wsHttpBinding>
<binding name="WroxAuthentication">
```