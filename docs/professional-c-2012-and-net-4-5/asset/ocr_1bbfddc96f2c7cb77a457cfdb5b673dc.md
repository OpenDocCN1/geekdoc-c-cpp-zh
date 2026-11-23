synchronous version of the API was used. Using the new async features from C# 5, with the async and await keywords, the async API calls are very easy to use. Chapter 13 has all the details about these new keywords. Besides using async APIs, you should also create async APIs with your application for tasks that can take a long time.

Async programming is just one part of fast and fluid. As previously mentioned, animations are also strongly supported in Windows 8, as they tie the user experience together in a natural, realistic way, but without causing distractions. The built-in controls already have animation, enabling you to program smooth transitions, rather than jarring changes. Using these built-in controls, it’s not necessary to define custom animations, although you can also do that if desired.

# Readability

Readability is critical to any application, and Windows 8 provides a comprehensive set of style application guidelines. These guidelines cover all typographic aspects of the user’s experience, including readable fonts, color, and letter spacing. For example, the Segoe UI font should be used for UI elements (buttons, date pickers), Calibri for text that the user reads and writes, and Cambria for larger text blocks.

# SAMPLE APPLICATION CORE FUNCTIONALITY

The example Windows 8 application developed in this section is used to create menu cards. The menus and pictures you will see are from my wife’s restaurant in the center of Vienna, http://www.kantine.at. You’re welcome to visit this restaurant.

With the application, a restaurant can create menu cards e.g., a breakfast and a dinner card, a soup card, and so on. With this functionality, the application makes use of XAML with C# to get information from the user to write data, deal with images for the menu cards, and any other tasks associated with the application.

Creating the sample app starts with the Blank App (XAML) template from the Windows Store category, as shown in Figure 38-4.

![](bbox=[0.09, 0.56, 0.75, 0.87])

FIGURE 38-4