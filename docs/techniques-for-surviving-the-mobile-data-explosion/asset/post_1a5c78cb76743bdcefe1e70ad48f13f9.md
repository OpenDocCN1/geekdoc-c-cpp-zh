
and identifying the role of the application in that model. Then, we look at some of the common techniques that can be used for improving power efficiency. Finally, we look at some of the best practices for writing power-efficient applications.

## 11.1 MODEL FOR POWER CONSUMPTION

The power consumption in a mobile phone comes from the use of various resources, for example, the screen, the processor, the GPS unit. As the various resources are used, they consume different amount of power and put a different amount of drain on the battery. Power efficiency requires the coordination of the state of different resources. This coordination can be modeled using a set of three abstractions.

The first abstraction is that of the physical resource itself. The physical resource is usually a hardware component in the mobile device. A resource can be turned on or off, or be put into one of several modes, each of which could use a different level of power. The resource’s operations are controlled by a component in software, which is the second abstraction, that of a resource manager. The resource manager is responsible for managing the state of the resource, and specifically deciding which of the many power modes the resource ought to be put into. Normally, there will be one resource manager for each resource in the device. The third abstraction is that of the resource consumer, a software component that needs access to the resource. There could be several resource consumers in the system, and the same software component may require access to more than one resource manager (Figure 11.1).

Mobile applications that developers write would usually be resource consumers, while the resource managers would be provided by the operating system of the mobile device. Depending on the implementation of the operating system on the mobile device, the applications may have direct access to the resource manager, or that access may be hidden from the application, and the resource manager can only be indirectly invoked when the application calls some higher-level interface exposed by the operating system.

![](img/27b3f610e1958de426c5be20e4e28c83_169_0.png)

Each resource that is turned on within a mobile device consumes some amount of power. The total power drain that is put on the device overall is the combination of the power consumed by each of the resources that are currently active within the system. Therefore, an effective approach to minimize power consumption is to try to reduce the number of resources that are used by an application.

Each of the devices within the mobile device have different amount of power consumption. The exact power consumption rate would depend on the model and the usage pattern of the device. However, some resources such as the network interface, the screen, the GPS component, or the graphics card are usually big sources of power consumption [55]. At any time, the resource managers have to keep any resource that is requested by any of the applications up, resulting in battery consumption. The key to reducing battery consumption is to reduce the number of resources that are powered on.

In order to enable the optimum power savings, each resource consumer should request access to resources that they actively need, and give up the resource as soon as its function is over. This will allow the maximum flexibility to the resource managers to turn off any of the resources that are not being actively used by any of the consumers.

Once the resource consumers have made their requests to the resource managers, the resource managers can use a variety of techniques to minimize the consumption of power. Some of the common techniques used for this purpose are listed in the next few sections.

The ability of any application developer to use these techniques is impacted significantly by the nature of the device for which the application is written. In general, all of these techniques are available to the operating system developer in the system. The resource managers are a component of the operating system. However, some operating systems may not export the interfaces for requesting resources in the software development kit available to application developers. Other operating systems would offer a power management interface to application developers, but only with limited abilities to control the state of a resource. As a result, the application developers may only be able to use a subset of the different techniques that are available for power management.

In the remainder of the chapter, we have gone into more detail on techniques which the application developer can use, providing only a high-level overview of the techniques available mostly to operating system developers.

![](img/27b3f610e1958de426c5be20e4e28c83_171_0.png)

### FIGURE 11.2 Duty cycling impact on battery life.

## 11.2 DUTY CYCLING

The concept of duty cycling is relatively straightforward. When a resource is not being used, it can be powered off. It is only turned on when there is a resource consumer actively using this resource. Duty cycling allows one to reduce the power consumed by a device when it is not actively used.

Figure 11.2 provides a simple illustration why duty cycling works. Assume that a resource consumes power at a constant rate when it is powered on. Starting from a fully charged battery, this would result in a linear discharge of the battery, and the single charge of the battery can run the resource till the battery charge runs down to zero. In real life, batteries and resources tend to have a significantly more complex relationship, but the simple model will suffice to illustrate the effectiveness of duty cycling. Now consider the charge on the battery when the resource is not used for some periods of time. This would result in the battery charge remaining the same for periods of inactivity and allow the same battery to last for a longer period of time. Figure 11.2 shows the graph when the resource is turned on during three intervals of time, allowing the battery to run the resource for a longer period of time. The battery life using duty cycling is much higher than the battery life without duty cycling.

The effectiveness of duty cycling depends on the power consumed by the resource when it is on, the power consumed by the resource when it is turned off, and the time it takes for the resource to be turned on or off. If a resource can be turned on and off relatively quickly, duty cycling is more effective. Duty cycling is less effective for resources that take a long time to turn on or off.

Suppose it takes the time t_on for a resource to be turned on from an off state and the time t_off to turn the resource off. The resource can be turned off for any time period t greater than t_on + t_off where no request for the resource is anticipated. The larger the time period when the resource can be turned off, the more power savings will be attained.

The scheme to decide when to turn on a resource and when to turn it off is called duty cycling strategy, and has the most crucial role in determining the power efficiency of the device. The strategy would generally predict how long the resource is to be turned off. In the case of resources where the t_off period is fairly small, the strategy could be to keep the resource turned off until a request for the resource is received. When this period is not negligible, strategies to forecast when the next request for the resource will arrive are used to determine the time the resource ought to be turned off.

## 11.3 POWER MODE MANAGEMENT

Power mode management is a generalization of the concept of duty cycling. In duty cycling, we considered a resource to be operating in two modes, either turned on or turned off. When the resource is turned off, it is using negligible amount of power. However, some resources are more flexible and allow several different modes of operation, each mode consuming power at a different rate.

A common example of a resource using different power modes is the processor in modern mobile devices. These processors generally consist of several hardware threads, and some of these processors allow operation in modes where the clock frequency can be turned down. Depending on the number of hardware threads that are turned on, and the clock frequency selected for operation, the processor consumes different amounts of power.

In power mode management, the resource manager needs to decide which of the different modes the resource ought to be running into. The estimation of the operational mode is determined on the basis of how much requests for the resource is needed, and which mode will be the most suitable to use to satisfy those requests in any given period of time.

## 11.4 COMMUNICATION AND COMPUTATION CLUSTERING

Some studies of power consumption in mobile applications have indicated that most of the energy is spent in input/output to devices (e.g., storage) and such events are clustered, often called by a few frequently occurring software routines [53]. If the events that require access to a resource are clustered, then the effectiveness of techniques like power mode management or duty cycling can be improved upon.
