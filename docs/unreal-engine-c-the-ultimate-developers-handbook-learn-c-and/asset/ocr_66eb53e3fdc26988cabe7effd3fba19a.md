![](bbox=[0.292, 0.092, 0.708, 0.333])

# Figure 10.16: Line Trace Hitting the First Cube Only

This is a good example of when being able to draw debug shapes comes in handy. If we weren't drawing the debug sphere, we would not know whether or not the trace hit was successful. We can also use debug lines to visualize the line trace as well.

Notice that when the Character faces one of the Shape_Cube objects that is set to either Overlap or Ignore the Visibility channel, there will be no successful hit.

![](bbox=[0.273, 0.552, 0.726, 0.822])

# Figure 10.17: Line Trace Not Getting a Hit

This is because we are only doing a single trace, hence the name LineTraceSingleByChannel . However, there exists a function that will