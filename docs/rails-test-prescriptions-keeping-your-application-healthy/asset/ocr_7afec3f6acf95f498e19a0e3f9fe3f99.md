Putting aside that there are a jillion ways the view code could pass the letter of this test and violate the spirit, here's the basic structure of a passing view, in `app/views/projects/show.html.erb`:

```
```erb
<h2>Status Reports for <%= @project.name %></h2>
<% @reports.each do |date| %>
  <div id="<%= date.to_s(:db) %>">
    <h3>Reports for <%= date.to_s(:long) %></h3>
    <% @reports[date].each do |report| %>
      <div id="<%= dom_id(report) %>">
        Yesterday I: <%= report.yesterday %>
        Today I will: <%= report.today %>
      </div>
    <% end %>
  </div>
<% end %>
```
```

This gives the view a div for each date and a nested div for each individual report.

# 4.3  So Far, So Good

At this point, we've completed our initial walk-through of Rails test-driven development. You should be able to add tests to a Rails application; use fixture data; test your controllers, models, and views; and have a feel for how the TDD quick test/code feedback loop works in practice.

The rest of the book is divided up based on what part of the application is under test. Part II deals with testing ActiveRecord models, getting data into your tests via fixtures and factories, and other data-related topics. Part III discusses testing controllers, views, and helpers, each of which has some special mechanisms to make the process easier.

The big third-party test frameworks, Shoulda and RSpec, are discussed in Part IV, while Part V covers integration testing, both using Rails itself and using external tools such as Webrat and Cucumber. Finally, Part VI talks about how to evaluate and improve your tests, using coverage testing, managing performance, and troubleshooting.