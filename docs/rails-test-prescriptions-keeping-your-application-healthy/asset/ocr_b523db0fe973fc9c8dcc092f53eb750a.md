# Chapter 4

# TDD, Rails Style

Now that we've got some successful test/code/refactor cycles down, we'll go through a more complicated TDD example, this time adding display logic to the application. In this example, we'll cascade our tests from layer to layer, between the controller, model, and view.

# 4.1  Now for a View Test

We've tested some model logic and some controller logic, but we still have two view tests that need to be written to close out the initial data entry feature. We'd like to validate that the form being generated actually contains the field names that the create() method expects—this little gap is one of the easiest ways for a problem to slip through the cracks of an otherwise air-tight Rails TDD process. Then let's test that the project show page actually displays the timeline of status reports for the project.

Testing view logic is a little bit different from testing model or controller logic. It’s more impressionistic and less precise. When testing views, it’s important to keep the larger goal of specifying the application logic in mind and not fritter away huge amounts of time trying to get the view tests ultra-complete and correct. It’s easy to write view tests that are detailed but add little to the amount of coverage in the test suite and are prone to breaking any time a web designer looks at the HTML code cross-eyed.