RSpec

```
    project.should_receive(:method).with(1)
```

Other filters include anything(), any_instance_of(), hash_including(), boolean(), duck_type(message), or a regular expression.

RR

```
    mock(project).method(1) { value }
```

Just set the arguments to the method when defined. There are special matchers that can be placed as an argument, including anything, is_a(), numeric, boolean, and duck_type. You can also put in a range or a regular expression.

# ## Doubling Any Instance of a Class

Three of the libraries also have special syntax that allow you to specify stub or mock behavior for any instance of the class that is created subsequent to that declaration. (Be careful, instances of the class previously created will not have the double behavior.) Typically, after the method declares that this double applies to all new instances, any other filter or expectation can be applied. In each example, the Project class is being decorated to return false when save() is called.

FlexMock

```
    flexmock(Project).new_instances.should_receive(:save => false)
```

After new_instances(), any FlexMock expectation or filter can be used.

Mocha

```
    Project.any_instance.expects(:save).returns(false)
```

RSpec

RSpec doesn't have an exact match for this feature; the closest workaround seems to be this:

```
    Project.stub!(:find).and_return(
        mock_model(Project, :save => false))
```

RR

```
    mock.instance_of(Project).save(false)
```