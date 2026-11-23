important lines of code are not the ones that print to the console and ask you to press the ‘any’ key, but the following lines:

```
let host = new ServiceHost( typeof<YahooWeatherService>, Array.empty )
host.Open()
```

The ServiceHost class knows how to read a configuration file and use that to start servicing requests according to said configuration. It is only at this point that all those attributes that were included in prior code written in this chapter start to get interpreted. Of course, the Open() method will fail if there is not a configuration file present that tells the ServiceHost what to do:

![](bbox=[0.03, 0.28, 0.08, 0.35])

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <system.serviceModel>
        <behaviors>
            <serviceBehaviors>
                <behavior name="serviceBehavior">
                    <serviceMetadata httpGetEnabled="false" />
                </behavior>
            </serviceBehaviors>
        </behaviors>
        <services>
            <service behaviorConfiguration="serviceBehavior" name="Weather">
                <clear />
                <endpoint address=""
                    binding="WeatherService"
                    addresses="basicHttpBinding"
                    name="basicHttp"
                    contract="ProSharp.Services.IWeatherService" />
                <endpoint binding="mexHttpBinding" name="mex"
                    contract="IMetadataExchange" />
            </service>
        </services>
        <client>
            <add addresses="http://localhost:8000/WeatherService" />
        </client>
    </system.serviceModel>
</configuration>
```

Code snippet App.config

The preceding code, typically in something like app.config, specifies how a service host will do its work. Much of this is boilerplate, but of particular importance are the attributes in <endpoint> and <host>. The <endpoint> maps a URL to a contract (in this case, WeatherService to ProSharp.Services.IWeatherService). The <host> provides information to the ServiceHost about what port and URL will be used to access the service.

Of course, there are many ways to configure a service, and the goal here isn’t to go through each one. The book Wrox Professional WCF 4: Windows Communication Foundation with .NET 4 is a great resource for further understanding of the details of WCF Service Host configuration.