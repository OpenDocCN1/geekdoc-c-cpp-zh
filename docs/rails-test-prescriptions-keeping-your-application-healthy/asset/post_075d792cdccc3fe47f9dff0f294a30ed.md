
method's purpose in life is to wait until something shows up. Then the bang operator would cause the entire assertion to fail. The lesson is that Capybara provides negative methods for a reason, and you should use them.

There's one other minor gotcha when using Rails as a driver: Capybara doesn't like an anchor tag with just a hash href, as in <a href=#>, so you'll need to avoid that in your Rails code.

### 14.6 Why Use the Rodents?

In some sense, it's difficult to provide stand-alone examples of Webrat and Capybara, because both tools have seen most of their usage inside Cucumber tests. Used with the core Rails tools, though, they can make the Rails integration tests behave more like acceptance tests. If Cucumber is not an option for practical or aesthetic reasons, adding either of these libraries can give you some of the acceptance test benefit.

At the moment, I tend to start a new project with Capybara, but there isn't enough difference between the two right now that I'd feel the need to convert already existing Webrat code. Of course, by the time you read this, the tools might have merged, in which case you should definitely use the one left standing.

Having looked at what core Rails offers for acceptance and integration testing, it's time to move on to a library that is specifically designed for acceptance testing, namely, Cucumber.

## Acceptance Testing with Cucumber

Cucumber is a tool for writing acceptance tests in plain language (I almost said in plain English, but that's too limiting—Cucumber speaks a lot of different languages, including LOLCat). It can be a great way to do acceptance testing simply and clearly, especially when you want a nontechnical client to sign off on your acceptance tests. On the other hand, Cucumber can also be a tempting way to spin your wheels while feeling like you are accomplishing something. There's a sweet spot, and we'll take a look at where that is in this chapter.

### 15.1 Getting Started with Cucumber

Cucumber is distributed as a gem. As I write this, the stable gem is 0.9.2. You also want to install either Webrat or Capybara, which Cucumber will use to define common web-browser simulation tasks (see Chapter 14, Write Better Integration Tests with Webrat and Capybara, on page 224). Rails 3. Cucumber has both a core gem and a separate gem for the Rails-specific parts.

If you're using Rails 3 and Bundler, the Cucumber gems go in your Gemfile like this—you can substitute Webrat for Capybara if you'd like. The cucumber-rails gem will automatically bring in the core cucumber gem.

```ruby
group :test do
  gem 'capybara',
  gem 'database_cleaner',
  gem 'cucumber-rails'
end
```

In Rails 2.3.x, the Cucumber gem can be specified in your environment.rb file or the test.rb-specific environment file. Then a rake gems:install and a rake gems:unpack:dependencies put Cucumber in the vendor/gems directory.

In either case, expect Cucumber to bring in a number of other gem dependencies. The GitHub wiki page for Cucumber at http://wiki.github.com/aslakhellesoy/cucumber is the best source for complete documentation and project status.

To start using Cucumber for Rails testing, you need to generate some files. Run the following command from the root directory of your application. In Rails 2.3.x, the command looks like this:

```
$ script/generate cucumber --testunit --capybara
      create  config/cucumber.yml
      create  config/environments/cucumber.rb
      create  script/cucumber
      exists  features/step_definitions
      create  features/step_definitions/web_steps.rb
      exists  features/support
      create  features/support/paths.rb
      create  features/support/env.rb
      exists  lib/tasks
      create  lib/tasks/cucumber.rake
```

In Rails 3, that first command is as follows:

```
script/rails generate cucumber:install --testunit --capybara
```

The options after the word cucumber allow Cucumber to generate support files based on the other tools you are using. I’ve decided to use the Test::Unit version of the Huddle code and also chosen Capybara. Unsurprisingly, the other supported options are --rspec and --webrat. However, the choice of tools should not affect the Cucumber experience overall. (Capybara, though, has a greater ability to test JavaScript actions through Cucumber.)

The generator creates a features directory, into which your actual Cucumber features go, as well as two subdirectories. One of the subdirectories contains some setup code; the other will be where you put your Cucumber step definitions, which we’ll learn more about in a moment. You also get a Rake file and a cucumber script, which lets you run Cucumber features from the command line and can be used to run just one Cucumber feature file, among other tricks. If you look at the database.yml file, you’ll see that it has been augmented with a Cucumber environment entry, making it at least theoretically possible to run your Cucumber features simultaneously with other tests and not have the two tests trip over each other. By default, Cucumber features run in the “test” environment, but you can change this by editing the features/support/env.rb file line whose default is `ENV['RAILS_ENV'] ||= 'test'`.[^1] The cucumber.yml file contains some setup settings that need not concern us at the moment.

### 15.2 Writing Cucumber Features

Cucumber allows you to write acceptance tests for new features in a lightly structured natural-language format and then convert those tests into executable Ruby code that can be evaluated for correctness. We’ll talk more about how this might affect your workflow in a little bit. First, let’s go through an example.

Right now, the Huddle application doesn’t have much of a user interface. There’s no way to associate a user or a user’s status reports with a project, for example. So, let’s create one. From the Huddle root directory, run the following command:

```sh
$ script/rails generate cucumber:feature users_and_projects
    exist  features/step_definitions
   create  features/manage_users_and_projects.feature
   create  features/step_definitions/users_and_projects_steps.rb
      gsub  features/support/paths.rb
```

In Rails 2.x, the initial command is script/generate feature.

The Cucumber generator gives you a new feature file where you put the actual Cucumber code[^2] and a Ruby file where you put the step definitions that bridge the gap between Cucumber and your actual Rails application. There’s also some boilerplate code, which is useful if you are trying to do acceptance test for basic CRUD functionality. (We are not, so I’m deleting it all.) There’s related boilerplate in the step definition file that’s going away as well.

[^1]: If you follow Cucumber development, you may have some whiplash here, because Cucumber did have a default “cucumber” Rails environment for a while, but it was removed as the default in the 0.9.x line.

[^2]: Technically, Cucumber is the entire system. The feature language is called Gherkin (an outstandingly fun word to say over and over again).

Instead, I’m going to describe the feature I do want. A Cucumber feature starts with a header:

Download huddle3/features/manage_users_and_projects.feature

```
Feature: Add users to project
  In order to make this program even minimally useable
  Pretty much everybody on the planet
  wants to be able to add users to a project
```

This is strictly for humans. The only Cucumber requirement in version 0.7 and up is that the first real line of the file (“real” line means not a comment and not a tag) must start off with the keyword Feature. Earlier versions of Cucumber have no constraints on the header.

After the header, there’s an optional background section.

Download huddle3/features/manage_users_and_projects.feature

Background:
  Given a project named "Conquer The World"
  And the following users

| login | email | password | password_confirmation |
| --- | --- | --- | --- |
| alpha | alpha@example.com | alpha1 | alpha1 |
| beta | beta@example.com | beta12 | beta12 |

The Background line is indented in-line with the In order to lines, meaning that it’s two spaces in from the left margin. Statements within the background are indented a further two spaces—Cucumber uses the indentation to infer structure, similar to Python or YAML. The Background statements are analogous to a startup block and are evaluated before each scenario is run. We’ll walk through the details of the statements in the background in just a moment.

An individual unit of a Cucumber feature is called a scenario. I’ve defined two. The first goes to the edit page display for a project:

Download huddle3/features/manage_users_and_projects.feature

```
Scenario: See user display on edit page
  Given that user "alpha" is a member of the project
  When I visit the edit page for the project
  Then I should see 2 checkboxes
  And the "alpha" checkbox should be checked
  And the "beta" checkbox should not be checked
```
