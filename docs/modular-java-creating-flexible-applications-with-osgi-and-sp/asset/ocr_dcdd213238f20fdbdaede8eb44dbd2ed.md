| Property | Default | What It Does |
| :--- | :--- | :--- |
| realm | OSGi Management Console | The name of the HTTP Authentication realm when prompting the user for administrator credentials |
| username | admin | The administrator user-name |
| password | admin | The administrator password |
| manager.root | /system/console | The context root of the web console application |
| default.render | bundles | The name of the default page to display in the web console |

Figure 10.1: The properties for configuring Felix Web Console

whatever reason, it needs many managed services, you'll configure the bundle through a managed service factory (which ConfMan configures with a properties file in a factories directory).

Because the web console is configured through a single managed service, its properties file will reside in the services directory.

Within the web console properties file, we can configure several things. The properties that can be configured for the Felix Web Console are shown in Figure 10.1.

Recall that we weren't too pleased with the default username and password for the web console. So, let's configure those first:

```
username=dudeadmin
password=letmein01
```

Now, just for fun, we can also tweak the authentication realm so that the login box is more suitable for our application:

```
realm=Dude, Where's My JAR? Administration
```

And, let's tweak the application path to be a bit shorter:

```
manager.root=/admin
```