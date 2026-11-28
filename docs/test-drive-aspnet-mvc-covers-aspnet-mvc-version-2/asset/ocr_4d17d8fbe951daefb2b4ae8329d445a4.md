# # Zero Unit Testing for the View

We don't have a unit test for the view. This is because we'd need to assert against the HTML Document Object Model (DOM), which makes unit testing difficult. Generally, testing the view requires a browser or headless browser such as Celerity.2 This is a much bigger investment of effort to unit test a single view, so we leave the UI elements to be tested by other frameworks such as Watir (or Watir in .NET) and Selenium RC.3

These are valuable tools and are a key component to application development best practices, but they are not required to test-drive code. Keep this in mind when customizing views and adding logic to them, because your unit tests will never cover them.

The design goal of our view is to be dumb. If we start seeing a large number of if/else statements in them, it's time to extract an HTML helper class that we can test-drive more easily. We can also consider moving the logic to the controller if it has more to do with interaction than display (we'll cover HTML helpers in depth in Section 6.2, Colorizing a Drop-Down List, on page 135, and we'll show an example of an open source grid HTML helper in Section 6.5, Replacing Web Controls with Advanced HTML Helpers, on page 146). If you really want to enforce the view to have minimal logic, consider using the alternative StringTemplate view engine.4

Let's look at the fruit of our labors by hitting [F5] or by clicking the Play icon (Figure 3.8, on the following page). By default, the first page you'll see is the HomeController's Index() action. To see the TodoController's action, you'll need to type in the URL http://localhost:4586/todo. The port number 4586 will vary based on your Visual Studio settings, so replace that port number with whichever one appears for you. The browser will now show you a working list of Todos.

Next up, we'll see how to add a new Todo.

2. Celerity is a Ruby-based browser that doesn't render graphically. Find out more at http://celerity.rubyforge.org.

3. Watir, Watir, and Selenium RC are all examples of UI/acceptance-level testing frameworks. Watir is available at http://wtr.rubyforge.org/. Watir is downloadable at http://watir.sourceforge.net/, and Selenium RC is at http://seleniumhq.org/projects/remote-control/.

4. http://code.google.com/p/string-template-view-engine-mvc/