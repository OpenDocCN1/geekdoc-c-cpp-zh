manager for web frameworks (and is used by Visual Studio). Notice here that jQuery (among other things) is an installed package for this template.

![](bbox=[0.23, 0.115, 0.77, 0.625])

FIGURE 19.11 The web client project we intend to use for consuming our HTTP services.

We also need to make both the client and service projects execute correctly inside Visual Studio at startup. To do so, right-click the solution in Solution Explorer and choose Properties. Here you will see the Startup Project options as shown in Figure 19.12. Select Multiple startup projects as shown and set their Action to Start. Also, use Project Dependencies to indicate that the client project depends on the service project.