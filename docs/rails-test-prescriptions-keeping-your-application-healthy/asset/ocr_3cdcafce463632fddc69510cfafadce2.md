The save_fixture() method is a helper method from JB's blog post that I have tweaked very slightly here:

```
Download huddle3_spec2/spec/spec_helper.rb
def save_fixture(raw_markup, name, parent_element="body")
  markup = html_for(raw_markup, parent_element)
  fixture_path = File.join(RAILS_ROOT, '/tmp/is_dom_fixtures')
  Dir.mkdir(fixture_path) unless File.exists?(fixture_path)
  File.file = File.join(fixture_path, "#{name}.fixture.html.erb")
  File.open(fixture_file, 'w') do |file|
    file.puts(markup)
  end
end
```

The save_fixture() method gets its HTML text from a method that uses Nokogiri to extract and clean up the HTML.

```
Download huddle3_spec2/spec/spec_helper.rb
def html_for(html, selector)
  doc = Nokogiri::HTML(html)
  remove_third_party_scripts(doc)
  content = doc.css(selector).first.to_s
  return convert_body_tag_to_div(content)
end
```

The exact details of the cleanup methods called here aren't that important. It cleans up third-party scripts by removing a known DOM element from the output. More importantly, it changes the body tag to a regular div tag because, as we'll see, we'll be injecting this text into an already existing Jasmine page. One important fact is that if you are trying this call from a RSpec controller method, you need to have called render_views (in RSpec 1.x, that's integrate_views) in the RSpec describe block so that RSpec will generate output.

From Jasmine, you can then use the fixture with the assistance of some helper methods that you can find online at http://github.com/pivotalb/js-fixture-example or in the code samples for this book at code/huddle3_rspec2/javascripts/helpers/load_fixture.js. The Github repository is a full application that shows how to incorporate the fixtures into a Rails apps. The downside is that it was written for RSpec 1.3, and the RSpec helper code needs a little bit of tweaking to work in RSpec 2.4

4. Most notably, the RSpec 1.3 helper code is implemented inside the class Spec::Rails::Examples::ControllerExampleGroup, and in RSpec 2, the fully qualified class name is RSpec::Rails::ControllerExampleGroup.