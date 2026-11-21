# Configurable Services

In the case of the UserService, no arguments are required for the constructor. But what happens if a service's constructor requires arguments? We can implement this by using a factory which is a function that can return any object when injected.

For instance, let's say we're writing a library for recording user analytics (that is, keeping a record of events of actions a user took on the page). In this scenario, we want to have an AnalyticsService with a catch: the AnalyticsService should define the interface for recording events, but not the implementation for handling the event.

![](bbox=[0.148, 0.363, 0.852, 0.752])

# Tracking Analytics on the events

Our user may, for instance, want to record these metrics with Google Analytics or they may want to use Optimizely, or some other in-house solution. Let's write an injectable AnalyticsService which can take an implementation configuration.