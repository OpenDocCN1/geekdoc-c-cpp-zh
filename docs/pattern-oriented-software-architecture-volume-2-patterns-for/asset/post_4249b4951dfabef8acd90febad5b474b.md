
As with the Time_Server above, the Clerk inherits from the Component class:

```
class Clerk : public Component {
public:
    // Initialize and terminate a <Clerk>.
    virtual void init (int argc, const char *argv[]);
    virtual void fini ();
    // <info>, <suspend>, and <resume> methods omitted.
    // Hook method invoked by a <Reactor> when a timeout
    // occurs periodically. This method contacts several
    // <Time_Server>s to compute its local notion of time.
    virtual void handle_event (HANDLE, Event_Type);
private:
    // The <Clerk_Connector> that connects and
    // initializes <Clerk_Handler>s.
    Clerk_Connector connector_;
    // A C++ standard library <list> of <Clerk_Handler>s.
    list<Clerk_Handler *> handler_list_;
};
```

By inheriting from Component, the Clerk can be linked and unlinked dynamically by a component configurator. Similarly, a component configurator can configure, control and reconfigure the Clerk it manages by calling its init (), suspend (), resume (), and fini () hook methods.

Our Clerk component establishes and maintains connections with Time_Servers and queries them to calculate the current time. The Clerk's init () method dynamically allocates Clerk_Handlers that send time update requests to Time_Servers connected via a Clerk_Connector. It also registers the Clerk with a reactor to receive timeout events periodically, such as every five minutes.

When the timeout period elapses, the reactor notifies the Clerk's handle_event () hook method. This method instructs the Clerk's Clerk_Handlers to request the current time at the time servers to which they are connected. The Clerk receives and processes these server replies, then updates its local system time accordingly. When Clients ask the Clerk component for the current time, they receive a locally-cached time value that has been synchronized with the global notion of time. The Clerk's fini () method shuts down and cleans up its connector and handlers.

The two alternative implementations of the time services are provided within two DLLs. The cristian.dll contains a factory that creates components that run the Cristian algorithm. Likewise, the berkeley.dll contains a factory that creates components that run the Berkeley algorithm.

## Example Resolved

In this section, we show how our example distributed time server implementation applies the Component Configurator pattern using a configuration mechanism based on explicit dynamic linking [SchSu94] and a comp.conf configuration script. The example is presented as follows:

- We first show how the configuration mechanism supports the dynamic configuration of Clerk and Time_Server components into application processes via scripting.
- We then show how these features allow Clerk components to change the algorithms used to compute local system time. In particular, after a new algorithm has been selected, a singleton Component_Configurator can reconfigure the Clerk component dynamically without affecting the execution of other types of components controlled by the component configurator.

There are two general strategies for configuring a distributed time component application: collocated and distributed. We outline each strategy to illustrate how a component configurator-enabled application can be dynamically (re)configured and run.

### Collocated configuration

This configuration uses a comp.conf script to collocate the Time_Server and the Clerk within the same process.

A generic main() program configures components dynamically using the process_directives() method of the Component_Configurator object and then runs the application's event loop. This event loop is based on the Reactor pattern (179):

```
int main (int argc, char *argv[]) {
    Component_Configurator server;

    // Interpret the comp.conf file specified in argv[1].
    server.process_directives (argv[1]);

    // Reactor singleton perform component processing and
    // any reconfiguration updates.
    for (;;)
        Reactor::instance ()->handle_events ();

    /* NOTREACHED */
}
```

The process_directives() method configures components into the server process dynamically as it interprets the following comp.conf configuration script:

```
# Configure a Time Server.
dynamic Time_Server_Component *
    cristian.dll:make_Time_Server()
    "-p $TIME_SERVER_PORT"

# Configure a Clerk.
dynamic Clerk_Component *
    cristian.dll:make_Clerk()
    "-h tango.cs.wustl:TIME_SERVER_PORT"
    "-p $TIME_SERVER_PORT"
    "-h atomic-clock.lanl.gov:TIME_SERVER_PORT"
    "-P 10" # polling frequency
```

The directives in comp.conf specify to the Component_Configurator how to configure a collocated Time_Server and Clerk dynamically in the same application process using the Cristian algorithm. The Component_Configurator links the cristian.dll DLL into the application's address space dynamically and invokes the appropriate factory function to create new component instances. In our example, these factory functions are called make_Time_Server() and make_Clerk(), which are defined as follows:

```
Component *make_Time_Server () { return new Time_Server; }
Component *make_Clerk () { return new Clerk; }
```

After each factory function returns its new allocated component, the designated initialization parameters in the comp.conf script are passed to the respective init() hook methods. These perform the corresponding component-specific initialization, as illustrated in implementation activity 4 [92].

### Distributed configuration

To reduce the memory footprint of an application, we may want to collocate the Time_Server and the Clerk in different processes. Due to the flexibility of the Component Configurator pattern, all that is required to distribute these components is to split the comp.conf script into two parts and run them in separate processes or hosts. One process contains the Time_Server component and the other process contains the Clerk component.

The figure below shows what the configuration looks like with the Time_Server and Clerk collocated in the same process, as well as the new configuration after the reconfiguration split. Note that the components themselves need not change, because the Component Configurator pattern decouples their processing behavior from the point in time when they are configured.

![](img/684ff3675353cc8b1d0fe86cb788627a_133_0.png)

### Reconfiguring an application's components

Now consider what happens if we decide to change the algorithms that implement components in the distributed time service. For example, we may need to switch from Cristian's algorithm to the Berkeley algorithm to take advantage of new features in the environment. For example, if the machine on which the Time_Server resides has a WWW receiver, the Time_Server can act as a passive entity and the Cristian algorithm may be appropriate. Conversely, if the machine on which the Time_Server resides does not have a WWW receiver, an implementation of the Berkeley algorithm may be more appropriate.

Ideally, we should be able to change Time_Server algorithm implementations without affecting the execution of other components of the distributed time service. Accomplishing this using the Component Configurator pattern simply requires minor modifications to our distributed time service configuration activities:

- 1 Modify the existing comp.conf script. We start by making the following change to the comp.conf script:

```
# Shut down <Time_Server>.
remove Time_Server
```

This directive instructs the Component_Configurator to shut down the Time_Server component, remove it from the Component_Repository, and unlink the cristian.dll if there are no more references to it.

- 2 Notify the component configurator to reinterpret the comp.conf script. Next we must instruct the Component_Configurator to process the updated comp.conf script. This can be triggered either in-band, such as via a Socket connection or a CORBA operation, or out-of-band, such as via a UNIX SIGHUP signal. Regardless of which triggering strategy is used, after the Component_Configurator receives a reconfiguration event, it consults its comp.conf script again and shuts down the Time_Server component by calling its fini() method. During this step the execution of other components should be unaffected.

- 3 Initiate reconfiguration. We can now repeat steps 1 and 2 to reconfigure the Berkeley Time_Server component implementation into an application. The comp.conf script must be modified with a new directive to specify that the Berkeley Time_Server component be linked dynamically from the berkeley.dll DLL:

```
# Configure a Time Server.
dynamic Time_Server_Component *
berkeley.dll:make_Time_Server()
"-p $TIME_SERVER_PORT"
```

Finally, an event is generated to trigger the Component_Configurator in the process to reread its comp.conf script and add the updated Time_Server component to the Component_Repository.
