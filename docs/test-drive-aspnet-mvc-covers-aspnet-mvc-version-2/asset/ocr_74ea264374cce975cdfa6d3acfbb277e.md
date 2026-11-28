# 3.2 Reading Data

Often the hardest thing to do when starting with TDD is to write the first test. This is especially true when a language or framework is new to us; the old pattern of writing the functional code first slips back, and before we know it, we’re writing code with zero test coverage. TDD takes discipline, but we end up learning more and building greater confidence as we master it.

In the case of ASP.NET MVC, a good place to start is to test-drive the controller, because it’s where so much of the application logic lives. Alternatively, you can start by test-driving your model, which we will do in Section 4.1, Implementing Equals for Topic, on page 73. In the end, you’ll need to test both models and controllers independently.

Before we can start testing our controller, we need to create the MVC project GetOrganized.

# MVC Project Structure

We installed MVC in Section 1.2, Installing MVC, on page 21, and this step is required before we can create a new MVC project. Once installed, we’ll be able to create the solution GetOrganized with the MVC project name Web.

Although the project name Web is generic, you’ll want to keep the project names simple to save screen real estate in the Visual Studio Solution Explorer. However, you’ll want to modify the project properties to add a custom namespace by right-clicking the project properties. Then change the default namespace to GetOrganized.Web.

This is the first time we’re looking at the project structure of an MVC project, so let’s take a quick tour (Figure 3.2, on the following page).

By default Visual Studio generates an AccountController and HomeController. You can remove and replace these with your own code, but they give us a starting point for most web applications. The AccountController deals with user login, and the HomeController serves up the default MVC starter page. We’ll touch more on the AccountController in Section 5.2, Logging In, on page 100.

Here’s the rest of the structure:

+   - Content holds all images, CSS, and other static files.
+   - Controllers holds all your controller classes.