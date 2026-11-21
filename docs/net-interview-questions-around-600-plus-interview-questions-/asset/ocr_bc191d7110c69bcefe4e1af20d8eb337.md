You an run the program and see the output. For running the program run the server program which is in server directory. Run "Server.exe" from BIN directory. If the EXE runs properly following will be the screen as shown below.

Now run "Client.exe" from client folder in BIN directory.Following will be the output seen.This means that the client connected to the server program and displayed the data in the server object. In the server object we have initialized value "testing......". In constructor of class "RemotingServer" same value is displayed at the client side as shown in figure below.

![](bbox=[0.1, 0.22, 0.9, 0.42])

Figure : 4.5 Client Program output of Remoting

# (A) What are the situations you will use singleton architecture in remoting?

If all remoting clients have to share the same data singleton architecture will be used.

# (A) What is fundamental of published or precreated objects in Remoting?

In scenarios of singleton or single call the objects are created dynamically. But in situations where you want to precrate object and publish it you will use published object scenarios.

```
Dim obj as new objRemote
obj.Initvalue = 100
RemotingServices.Marshal (obj,"RemoteObject")
```

As shown in above sample following changes will be needed on server side. RemotingConfiguration.RegisterWellKnownServiceType is replaced by RemotingServices.Marshal (obj,"RemoteObject") where "obj" is the precrated objected on the server whose value is initialized to 100.

# (A) What are the ways in which client can create object on server in CAO model?

There are two ways by which you can create Client objects on remoting server :