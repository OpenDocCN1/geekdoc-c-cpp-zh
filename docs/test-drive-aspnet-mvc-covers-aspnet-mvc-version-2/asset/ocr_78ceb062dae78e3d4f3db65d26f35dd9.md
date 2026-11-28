doing. Monitoring that your website is up and running is important so that you can respond quickly if it does go down.

ASP.NET has a built-in health monitoring solution that covers certain events such as start-up and shutdown. These types of events are useful to monitor because when you're supporting your application, it's important to know how many servers are available. Similar to logging frameworks, monitoring can also be configured to be sent to many different sources. The good thing about ASP.NET's application health monitoring is that it takes only a single line to configure:

```
Download security/cr0HandlingAndLogging/Web.Config
```

```
<system.web>
  <healthMonitoring Enabled="true" />
</system.web>
```

Inside the Web.config file, add the health monitoring config section. This will by default direct ASP.NET errors to the Windows event logs. It can also be set up to send email notifications or write to a database. If you want to send these events to another source, like Twitter, for example, you can always implement your own System.Web.Management.WebEventProvider.

# Up Next

We've learned to apply additional security to our applications and protect against malicious users. We've also worked through setting up more robust error handling and logging so that our application is easier to monitor.

We've built our ASP.NET MVC application from start to finish. There's just one thing left to do: deploy it into production.