passed to the respective init() hook methods. These perform the corresponding component-specific initialization, as illustrated in implementation activity 4 [92].

Distributed configuration. To reduce the memory footprint of an application, we may want to collocate the Time_Server and the Clerk in different processes. Due to the flexibility of the Component Configurator pattern, all that is required to distribute these components is to split the comp.conf script into two parts and run them in separate processes or hosts. One process contains the Time_Server component and the other process contains the Clerk component.

The figure below shows what the configuration looks like with the Time_Server and Clerk collocated in the same process, as well as the new configuration after the reconfiguration split. Note that the components themselves need not change, because the Component Configurator pattern decouples their processing behavior from the point in time when they are configured.

![](bbox=[0.05, 0.46, 0.95, 0.75])

Reconfiguring an application's components. Now consider what happens if we decide to change the algorithms that implement components in the distributed time service. For example, we may need to switch from Cristian's algorithm to the Berkeley algorithm to take advantage of new features in the environment. For example, if the machine on which the Time_Server resides has a WWW receiver, the Time_Server can act as a passive entity and the Cristian