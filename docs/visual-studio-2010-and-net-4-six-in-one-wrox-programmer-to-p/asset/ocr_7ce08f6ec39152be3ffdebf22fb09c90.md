# LISTING 10-24: AppInfo.cs

```
using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;

namespace MefGreetings
{
    [Export(typeof(IContextInfo))]
    class AppInfo : IContextInfo
    {
        public IDictionary<string, string> GetContextInfo()
        {
            return new Dictionary<string, string>
            {
                { "UserName", Environment.UserName },
                { "MachineName", Environment.MachineName }
            };
        }
    }
}
```

AppInfo is a service object in the application that can be accessed through the IContextInfo contract identity. Listing 10-25 shows how the UserGreeting class should be modified to utilize this contract.

# LISTING 10-25: The Modified UserGreeting.cs File

```
using System;
using System.ComponentModel.Composition;

namespace MefGreetings
{
    [Export(typeof(IGreetings))]
    class UserGreeting : IGreetings
    {
        [Import]
        IContextInfo ContextInfo { get; set; }

        public string SayHello()
        {
            string userName;
            var props = ContextInfo.GetContextInfo();
            props.TryGetValue("UserName", out userName);
            return "Hello " + userName ?? "<None>";
        }
    }
}
```