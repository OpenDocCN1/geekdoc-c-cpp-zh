# Working with View Controllers

View controllers simplify view management for many iOS applications. Each view controller owns a hierarchy of views, which presents a complete element of a unified interface. View controllers enable you to build applications that centralize many tasks, including orientation changes and responding to user actions. This chapter looks at using view controller–based classes and how to apply them to real-world situations for both iPhone/iPod and iPad design scenarios.

# View Controllers

As their name suggests, view controllers provide the *controller* component of iOS’s Model-View- Controller design pattern. Each view controller manages a set of views that comprise a single user-interface component within an application. View controllers coordinate view loading and appearance as well as participate in responding to user interactions.

View controllers also harmonize with the device and underlying operating system. When a user rotates the device, for example, the view controller may update its views’ layout. When the OS encounters a low-memory scenario, controllers respond to memory warnings.

In short, view controllers provide central management. They negotiate with a range of orthogonal development requirements sourced from views, models, iOS, and the device itself.

View controllers also centralize presentation metaphors. The ability to layer view controllers in containers extends the paradigm to exciting custom designs. The most common styles of system-supplied parent/child view controllers include navigation controllers that allow users to move their attention from view to view, page view controllers that present virtual books, tab controllers that offer pushbutton access to multiple child controllers, and split view controllers that offer master-list/detail presentations.