To make this work, we need to add has_and_belongs_to_many() lines to both Project and User. In app/models/project.rb, do this:

```
class Project < ActiveRecord::Base

  has_many :status_reports
  has_and_belongs_to_many :users
```

And in app/models/user.rb, do this:

```
class User < ActiveRecord::Base

  has_and_belongs_to_many :projects
```

OK, we have one more that will pass before we get to the hard stuff:

Download huddles/features/step_definitions/users_and_projects_steps.rb

```
When /^I visit the edit page for the projects\/
  visit("/projects/#{project.id}/edit")
end
```

In this case, I'm using the visit() method, provided by Capybara to simulate a browser call to the given URL. You can read more about Capybara in Chapter 14, Write Better Integration Tests with Webrat and Capybara, on page 224; for the moment, all we need to know is that Cucumber lets us call Capybara functions to simulate user actions. This step also passes as is.

If you are at all inclined to be sceptical about Cucumber's general awesomeness, right about now you may be wondering “What's the point of all this silliness?” So far, we've written some formal-sounding natural language stuff and some Ruby that has served merely to confirm things about our application that we already know, at the cost of something like a page of code.

True, so far—although to some extent this is a side effect of the fact that we're adding Cucumber tests to an application that already exists. In much the same way that adding tests to an existing legacy application has some cost, adding the first Cucumber tests to an existing non-Cucumber'd program has some cost. In essence, we're paying off some of the technical debt accrued by Huddle for not having acceptance tests. However, it is easier to add Cucumber tests to an existing program than unit tests—since Cucumber works only at the level of user input and output, any crazy or messed-up code structures in the application code don't really affect it.

As for the eventual benefit, bear with me for a little bit. I'll make that case after we complete the successful scenarios.