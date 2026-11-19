With the information you gather from these diagrams, combined with the Android classes that your project requires, it becomes increasingly important to think about where and how to implement classes in relation to one another as your project progresses. The larger your project gets without proper organization and planning, the more your code base resembles spaghetti code: that is, unstructured, tangled, overly complex, and very difficult to follow.

# Planning User Interactions

Having an idea of the objectives a user seeks to accomplish in your application is a great foundation for moving your project forward. With this information in mind, you should take some time to plan how users will interact with your application and how they will proceed through the application to accomplish their desired tasks. You can begin planning user interactions by thinking about user flows and creating screen maps.

# User Flows

A user flow is the path the user takes through an application to accomplish a particular goal. This goal may be closely related to one or more use stories, because a user must often take multiple actions in order to accomplish a particular goal. When designing user flows, remember to keep the steps to the minimum required in order to accomplish the goal while maintaining an optimal experience for the user. Too many steps may lead to unnecessary confusion or frustration.

You should also limit the number of user flows your application provides. As we mentioned earlier, you should not try to create a solution for every type of user. Instead, specialize by fulfilling a need that helps users make their lives easier. A few user flows per application are common, but you probably will design at least one or two key flows that a user performs frequently.

# Screen Maps

One way to determine the user flows or key flows for your application is by designing a screen map, which is a way to visualize the relationships among the screens of your application. The organization of a screen map will vary from application to application. Some maps may involve just one or two screens, whereas others could have dozens.

You can assign a screen map by first creating a list of all the screens that your application will need, and then connecting them to show their relationships.

> **Note**
> 
> Not all user interactions may require you to build a screen within your application. For example, notifications for your application appear in the status bar, but you do not have to build the status bar. You just need to integrate with the Android APIs for displaying notifications to the user. Keep these things in mind when creating your user flows and screen maps.