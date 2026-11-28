is anticipated. The larger the time period when the resource can be turned off, the more power savings will be attained.

The scheme to decide when to turn on a resource and when to turn it off is called duty cycling strategy, and has the most crucial role in determining the power efficiency of the device. The strategy would generally predict how long the resource is to be turned off. In the case of resources where the t_off period is fairly small, the strategy could be to keep the resource turned off until a request for the resource is received. When this period is not negligible, strategies to forecast when the next request for the resource will arrive are used to determine the time the resource ought to be turned off.

# 11.3 POWER MODE MANAGEMENT

Power mode management is a generalization of the concept of duty cycling. In duty cycling, we considered a resource to be operating in two modes, either turned on or turned off. When the resource is turned off, it is using negligible amount of power. However, some resources are more flexible and allow several different modes of operation, each mode consuming power at a different rate.

A common example of a resource using different power modes is the processor in modern mobile devices. These processors generally consist of several hardware threads, and some of these processors allow operation in modes where the clock frequency can be turned down. Depending on the number of hardware threads that are turned on, and the clock frequency selected for operation, the processor consumes different amounts of power.

In power mode management, the resource manager needs to decide which of the different modes the resource ought to be running into. The estimation of the operational mode is determined on the basis of how much requests for the resource is needed, and which mode will be the most suitable to use to satisfy those requests in any given period of time.

# 11.4 COMMUNICATION AND COMPUTATION CLUSTERING

Some studies of power consumption in mobile applications have indicated that most of the energy is spent in input/output to devices (e.g., storage) and such events are clustered, often called by a few frequently occurring software routines [53]. If the events that require access to a resource are clustered, then the effectiveness of techniques like power mode management or duty cycling can be improved upon.