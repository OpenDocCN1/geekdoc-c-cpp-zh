![](bbox=[0.13, 0.1, 0.86, 0.27])

# FIGURE 11.2 Duty cycling impact on battery life.

# 11.2 DUTY CYCLING

The concept of duty cycling is relatively straightforward. When a resource is not being used, it can be powered off. It is only turned on when there is a resource consumer actively using this resource. Duty cycling allows one to reduce the power consumed by a device when it is not actively used.

Figure 11.2 provides a simple illustration why duty cycling works. Assume that a resource consumes power at a constant rate when it is powered on. Starting from a fully charged battery, this would result in a linear discharge of the battery, and the single charge of the battery can run the resource till the battery charge runs down to zero. In real life, batteries and resources tend to have a significantly more complex relationship, but the simple model will suffice to illustrate the effectiveness of duty cycling. Now consider the charge on the battery when the resource is not used for some periods of time. This would result in the battery charge remaining the same for periods of inactivity and allow the same battery to last for a longer period of time. Figure 11.2 shows the graph when the resource is turned on during three intervals of time, allowing the battery to run the resource for a longer period of time. The battery life using duty cycling is much higher than the battery life without duty cycling.

The effectiveness of duty cycling depends on the power consumed by the resource when it is on, the power consumed by the resource when it is turned off, and the time it takes for the resource to be turned on or off. If a resource can be turned on and off relatively quickly, duty cycling is more effective. Duty cycling is less effective for resources that take a long time to turn on or off.

Suppose it takes the time t_on for a resource to be turned on from an off state and the time t_off to turn the resource off. The resource can be turned off for any time period t greater than t_on + t_off where no request for the resource