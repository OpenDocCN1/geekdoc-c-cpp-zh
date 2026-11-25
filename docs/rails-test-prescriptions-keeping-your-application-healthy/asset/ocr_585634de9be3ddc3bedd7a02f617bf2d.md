```
1) Failure:
test_a_sample_mock(ProjectTest) [/test/unit/project_test.rb:46]:
not all expectations were satisfied
unsatisfied expectations:
- expected exactly once, not yet invoked:
#<Mock::Ox:0x5550bc8>.weight(any_parameters)
satisfied expectations:
- expected exactly once, already invoked once:
#<Mock::Ox:0x5550bc8>.name(any_parameters)
```

It fails because the first line sets up two mock expectations, one for mocky.name() and one for mocky.weight(), but only one of those two mocked methods are called in the test. Hence, it's an unsatisfied expectation. To pass the test, add a call to mocky.weight():

```
test "a sample mock" do
  mocky = mock(:name => "Paul", :weight => 100)
  assert_equal("Paul", mocky.name)
  assert_equal(100, mocky.weight)
end
```

The method for adding a mock expectation to an existing object is expects():5

```
Download huddle_mocha/test/unit/project_test.rb
```

```
test "lets mock an object" do
  mock_project = Project.new(:name => "Project Greenlight")
  mock_project.expects(:name).returns("Fred")
  assert_equal("Fred", mock_project.name)
end
```

All the modifiers we've seen so far were applied to stubs, like returns(), raises(), any_instance(), and with(), or all the pattern matchers can be added to a mock statement. For example, the controller test for create and update failure can be changed to use true mocks:

```
Download huddle_mocha/test/functional/projects_controller_test.rb
```

```
test "mock fail create gracefully" do
  assert_no_difference('Project.count') do
    Project.any_instance.expects(:save).returns(false)
    post :create, :project => { :name => 'Project Runway' }
    assert_template('new')
  end
end
```

```
test "mock fail update gracefully" do
```

5. I have no idea why they didn't use mocks, which would seem more consistent.