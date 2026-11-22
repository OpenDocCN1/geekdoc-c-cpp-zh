# FIGURE 17.18 A statechart equivalent to Figure 17.17.

![](bbox=[0.07, 0.13, 0.42, 0.38])

# FIGURE 17.19 Statechart (a) without and (b) with superstate.

![](bbox=[0.52, 0.13, 0.88, 0.43])

An action is assumed to take place essentially instantaneously, but an activity may take place less quickly, perhaps over several seconds.)

UML supports a wide variety of different types of actions and events in statecharts. For instance, an event can be specified in terms of words like when or after. Therefore, an event might stipulate when (cost > 1000) or after (2.5 seconds).

A statechart with a large number of states tends to have a large number of transitions. The many arrows representing these transitions soon make the statechart look like a large bowl of spaghetti. One technique for dealing with this is to use a superstate. Consider the statechart of Figure 17.19(a). The four states A, B, C, and D all have transitions to Next State. Figure 17.19(b) shows how these four states can be combined into one superstate, ABCD Combined, which needs only one transition, as opposed to the four in Figure 17.19(a). At the same time, states A, B, C, and D still exist in their own right, so any existing actions associated with those states are not affected nor are any existing transitions into those states. Another example of a superstate is shown in Figure 17.20, where the four lower states of Figure 17.16 are unified into one superstate, MSG Foundation Combined, leading to a cleaner and clearer diagram.

# 17.8 Activity Diagrams

Activity diagrams show how various events are coordinated. They are therefore used when activities are carried out in parallel.

Suppose a couple seated at a restaurant orders their meal. One orders a chicken dish; the other orders fish. The waiter writes down their order and hands the order to the chef so that she knows what dishes to prepare. It does not matter which dish is completed first because the meal is served only when both dishes have been prepared. This is shown in