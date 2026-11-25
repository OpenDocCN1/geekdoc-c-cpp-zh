
And the second goes to what happens when the edit form is actually submitted:

```
Download huddle3/features/manage_users_and_projects.feature
Scenario: See users in project edit
  Given I am on the edit page for "Conquer The World"
  When I check "alpha"
  And I press "Update"
  Then I am taken to the show page for "Conquer The World"
  And I should see "alpha@example.com"
  And I should not see "beta@example.com"
```

A Cucumber scenario has a basic structure with three parts: Given, which indicates a precondition to the action; When, indicating a user action that changes the state of the application; and Then, verifying the result of the state change. A line beginning with And belongs to its most immediate predecessor clause. For the most part, though, the distinction between Given, When, and Then is for the humans; Cucumber does not require the steps to be in a particular order, nor is the Given/When/Then header used to determine which step definition is matched.

Obviously, the items in the Background clause are all expected to be Given. As for the rest of each clause, that's pretty much free-form; it's the step definitions that give those structure. Oh—the thing that looks like a table in the Background clause. Guess what? It's a table, and that's the preferred method of defining a set of data for a Cucumber feature, rather than using fixtures or factories.

As it happens, this feature can be executed right now, using the command rake cucumber. At the moment, however, we must comment out the before_filter :require_user_line in app/controllers/application_controller.rb. (We'll see how to handle logins from Cucumber in Section 15.6, Login and Session Issues with Cucumber, on page 251.) Running the features is not going to do much yet.

Each scenario gets run step-by-step: if your terminal accepts it, the results are color-coded for success, failure, skipped due to an earlier failure, and undefined. Here is enough of the output to get the gist:

```
$ rake cucumber
UUUUUUU--UU--U--
2 scenarios (2 undefined)
15 steps (7 skipped, 8 undefined)
0m0.022s
```

At the end, you get a summary. The “15 steps” is a count of the steps in the background section as part of each test: the two scenarios define eleven steps, then the two background steps are run twice, giving a total of fifteen steps. After that, you get some handy boilerplate descriptions of the steps that are undefined, suitable for pasting directly into your step definition page.

You can implement step definitions for undefined steps with these snippets:

```
Given /a project named "([\w ]+)"/ do |arg1|
  pending # express the regexp above with the code you wish you had
end

Given /the following users$/ do |table|
  # table is a Cucumber::Ast::Table
  pending # express the regexp above with the code you wish you had
end
```

«many other undefined steps»

## 15.3 Writing Cucumber Step Definitions

Step definitions need to be created for each undefined step. Cucumber does its level best to create useful step definition shells for undefined steps when run. We can paste these shells directly into the features/step_definitions/users_and_projects_steps.rb file, at least as a start.

As you can see from the sample, each step definition starts with a regular expression that defines what steps match it. When a matching step is found, the block attached to that step definition is executed. Groups in the regular expression that are, as always, marked by parentheses, are passed as arguments to the block, which enables a single step definition to match many different steps. Since we want this step to actually create a project, we need to tell Cucumber how to accomplish that creation:

```
Download huddle3/features/step_definitions/users_and_projects_steps.rb

Given /a project named "(.+?)"/ do |project_name|
  @project = Project.create!(:name => project_name)
end
```

## Running Cucumber

The cucumber-rails gem provides three separate Rake tasks to run Cucumber: rake cucumber (also called as rake cucumber:ok) is the default. This will run all features that are not tagged as @wip, or “work in progress.” See Section 15.7, *Annotating Cucumber Features with Tags*, on page 252.

Alternatively, you can run only in-progress features with the command rake cucumber:wip, which runs all scenarios tagged with @wip. The cucumber:wip task also has the same behavior as a Cucumber command-line option also called wip, namely, that it expects all the tests to fail—otherwise they wouldn’t be “work in progress.” The cucumber:wip task also fails if there are more than three scenarios tagged as wip, although you can change this parameter by editing the default options in the config/cucumber.yml file.

You can run both in-progress and not-in-progress tasks with the rake cucumber:all task, which will run all scenarios. Alternatively, you can run rake cucumber:rerun, which when first called will run the entire suite and make a note of which scenarios failed. If there are known failing scenarios, subsequent runs of rake cucumber:rerun will automatically be limited to the failing scenarios until they pass.

You can also use the cucumber command-line script directly for more options, including the ability to specify tagged scenarios to run. There’s more on that in Section 15.7, *Annotating Cucumber Features with Tags*, on page 252. Further behavior of the Rake tasks can be tweaked by changing parameters that are stored in the file config/cucumber.yml.

This step definition matches the step `Given` a project named 'Conquer The World'. The regular expression group notation causes Conquer The World to be the argument to the block and, eventually, the name of a new project added to the database. Assigning that project to @project allows the project to be accessed from other steps, though you do need to be careful with instance variables. Creating too many instance variables makes steps more interdependent, and as a result, it's more challenging to reuse steps in multiple scenarios.

The way I like to work when using Cucumber is to go one step at a time. Define the step, and then add any regular tests and code needed to make the step pass. (At least, that's how I like to work with Cucumber this week. It's very flexible, and my workflow changes.) In other words, a failing line in a Cucumber scenario triggers a regular Rails test in the same way that a failing Rails test triggers application code. Sometimes this means going back to Cucumber and changing the scenarios around some, especially when setting up the available data.

This step already passes. Let’s move on. The next step is `And` the following users. The step definition is as follows:

Download `huddle3/features/step_definitions/users_and_projects_steps.rb`

```ruby
Given /^the following users$/ do |user_data|
  User.create!(user_data.hashes)
end
```

Starting with maybe the most obvious point, even though the step is actually introduced in the scenario with *And* since it’s actually part of the `Given` clause, we describe it with a `Given` step definition.

The body of this definition shows how to use the table data. The data comes in as a custom Cucumber object; calling `hashes()` on the object converts the object to an array of hashes, with keys corresponding to the first row of the table and the values corresponding to each remaining row in turn. With the table that was written in the feature, this means that two users are created with the logins *alpha* and *beta*. This step passes already as well.

Moving on to the actual scenario, we start with one more given: `Given` that user *alpha* is a member of the project. This is another relatively easy one that passes without much further work:

Download `huddle3/features/step_definitions/users_and_projects_steps.rb`

```ruby
Given /^that user '(.*)' is a member of the project$/ do |login|
  User.find_by_login(login).projects << @project
end
```
