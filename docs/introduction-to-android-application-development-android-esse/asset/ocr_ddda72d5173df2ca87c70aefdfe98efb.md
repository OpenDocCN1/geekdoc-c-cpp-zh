![](bbox=[0.185, 0.102, 0.785, 0.362])

Figure B.19 Emulator at port 5554 (left) crafting a text message to send to another emulator at port 5556 (center and right).

# # Interacting with the Emulator through the Console

In addition to using Device Monitor to interact with the emulator, you can also connect directly to the Emulator console using a Telnet connection and then issuing commands. For example, to connect to the Emulator console of the emulator using port 5554, you would do the following:

```
telnet localhost 5554
```

You can use the Emulator console to issue commands to the emulator. To end the session, just type quit or exit. You can shut down this instance of the emulator using the kill command.

> **Warning**
> 
> You may need to enable Telnet on your system in order to proceed through the following sections if this has not already been done.

# ## Using the Console to Simulate Incoming Calls

You can simulate incoming calls to the emulator from specified numbers. The console command for issuing an incoming call is shown here:

```
gsm call <number>
```