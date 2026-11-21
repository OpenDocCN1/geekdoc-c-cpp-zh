# Responsive Web Layout with Bootstrap 3

The Bootstrap framework is made up of CSS and JavaScript (using jQuery) that work together to create a mobile-first, responsive design for a website by default. Mobile-first means that Bootstrap is built to check the screen size of the device requesting your page and then only render the portions of the CSS that can be displayed by the device. This keeps the CSS lean based on the device. Of course, a larger device (with more processing power) will load the richer CSS.

Responsive design is part of this mobile-first strategy. It refers to the ability of the design to respond to screen real estate. This typically means collapsing the layout, simplifying the navigation (even moving it off the page into a foldout menu), and more. The mobile-first, responsive design allows your website to automatically adapt to phone, tablets, and larger screens without writing different HTML or CSS.

Bootstrap is extremely popular because it solves a key issue with websites. Users now expect this type of behavior from the sites they visit. Thankfully, Bootstrap makes it easy to implement mobile-first, responsive designs. Let’s take a look.

# The Bootstrap Files in the ASP.NET Templates

Bootstrap is included by default in many of the ASP.NET templates. This includes the ASP.NET 5 Web Site template. Recall from Chapter 17 that these files are installed in the wwwroot/lib folder under the folder named bootstrap. Figure 18.6 shows these files in Solution Explorer. Notice too the bower_component folder (accessed via the Solution Explorer, Show all Files option). This folder contains all of Bootstrap. Gulp then generates what is required for the given build and target environment.