Later this config file can be loaded using the following code.

```
RemotingConfiguration.Configure(AppDomain.CurrentDomain.SetupInformation.ApplicationBase & "Server.config")
```

Same way we also have client.config file for loading the client remoting parameters.

```
<configuration>
<system.runtime.remoting>
<application name="Client">
<client url="tcp://localhost:9000/RemoteObject">
<wellknown
type="CommonInterface.ICommon, Icommon"
url = "tcp://localhost:9000/Server/RemoteObject" />
</client>
<channels>
<channel ref="tcp client" />
</channels>
</application>
<system.runtime.remoting>
</configuration>
```

client remoting can then load the configuration file by using :

```
Dim IobjCommon As CommonInterFace.ICommon
Dim StrData As String
Dim objServiceEntries As WellKnownClientTypeEntry()
RemotingConfiguration.Configure(AppDomain.CurrentDomain.SetupInformation.ApplicationBase & "Client.config")
objServiceEntries = RemotingConfiguration.GetRegisteredWellKnownClientTypes()
IobjCommon = Activator.GetObject(GetType(Icommon), objServiceEntries(0).ObjectUrl.ToString())
StrData = IobjCommon.GetValue()
Console.WriteLine (" Serve side Data is " & StrData)
Console.ReadLine()
```

Note : Complete source is provided in CD in folder "RemotingObjectLifeTime".If you run Server and Client following output can be seen. All source is compiled using VS2005 BETA1