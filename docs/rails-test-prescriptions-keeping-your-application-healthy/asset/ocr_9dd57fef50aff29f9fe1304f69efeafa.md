Rails if RSpec is installed; in Rails 2, they are a separate set of generators that you need to use instead of the Rails defaults.

+   • Custom, Rails-specific example group classes that are automatically associated with the specific RSpec directory that the file is in. So, files in the spec/controllers directory automatically have RSpec controller functionality.

+   • Matchers for specific Rails features that are part of each example group. In most cases, these matchers are wrappers around Rails assertions.

In this code sample, I re-created the Huddle application using the steps from Appendix A, on page 321, up until the point where the appendix indicates you need to have RSpec installed. At that point, add the following to your bundler Gemfile—remember, we’re using Rails 3 and RSpec 2.9:

```
group :development, :test do
  gem 'rspec-rails', ">= 2.0.0"
end
```

RSpec needs to be in the test group because it’s a test tool, and it needs to be in the development group so the generators it defines are accessible from the command line during development.

At this point, if you continue with the Devise setup, you’ll see an RSpec-generated test file:

```
% rails generate devise:install
% rails generate devise User
  invoke  active_record
  create    app/models/user.rb
  invoke    rspec
  create      spec/models/user_spec.rb
  inject  app/models/user.rb
  create  db/migrate/20100822050454_devise_create_users.rb
  route  devise_for :users
```

There isn’t much to that generated user_spec.rb file, but note that Rails automatically passes off to RSpec to create it. We can get a more interesting set of boilerplate tests by re-creating the Huddle resources (output edited to show only RSpec).

9. Instructions on installing RSpec with Rails 2 depend on exact versions and can be found at http://wiki.github.com/dchelimsky/rspec-rails.