You'll get this:

+   The .rspec file, where RSpec run options go. Initially, the only option is --colour.²

+   The spec directory, where your specs go. RSpec does not automatically create subdirectories like controller and model. Those are created by the generators when you build specs in those directories for the first time.

+   A spec_helper.rb file that is the RSpec analogy to test_helper.rb. It contains some setup options and is a good place to put methods you want to be available to all tests.

In addition, the rspec-rails gem does a couple of other things when loaded via a Rails 3 Railtie subclass:

+   Adds a Rake file that resets the default Rake task to run the RSpec spec files and also defines subtasks such as spec:models to run part of the specs at once.

+   RSpec sets itself up as the test framework for the purposes of future generators. Later, when you set up, say, a generated model or resource, RSpec's generators are automatically invoked to create appropriate spec files. This process is different from in Rails 2.x, where RSpec has to provide its own custom generator tasks.

Now that RSpec is installed, let's go over the basic concepts. They boil down to four words: describe, it, should, and mock.

# 12.2 RSpec in Ten Minutes

Here's just about the smallest RSpec file that still shows off RSpec's main features:

```
describe Project do
  it "should be able to abbreviate its name" do
    mock_project = mock_model(Project, :name => "My Big Project")
    mock_project.abbr.should == "MyBP"
  end
end
```

As small as this example may be, it demonstrates four of the key features of RSpec.

2. In RSpec 1.3.x, these options were located in spec/spec.opts.