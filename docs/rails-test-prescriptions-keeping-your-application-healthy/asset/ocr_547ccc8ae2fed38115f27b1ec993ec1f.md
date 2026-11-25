One possible use of `with()` is to help work around the issue with Active-Record objects mentioned in the previous section. Anthony Caliendo came up with the following clever solution for creating a mock or stub on an ActiveRecord object in your test and getting it to still be applied to the ActiveRecord object created by the controller.⁴

Remember, the problem is that the database call from the controller creates a completely different Ruby object than the one you've attached a stub to. But you can dig into the ActiveRecord internals and define this in your test helper:

```
```ruby
def mock_active_records(records)
  records.each do |record|
    record.class.stubs(:instantiate).with(
      has_entry('id' => record.id.to_s)).returns(record)
    record.stubs(:reload).returns(record)
  end
end
```
```

The key phrase here is `stubs(:instantiate).with` in line 3. That method is called with a set of key/value pairs used to create an ActiveRecord object. Then in line 4, Mocha's `has_entry` decorator is used to declare that if the set of key/value pairs contains an entry for the `id` that matches the known record's ID, then return that object directly. The `instantiate()` method is called from `ActiveRecord::Base.find()`, so any mechanism for trying to retrieve this object from the database will be caught here such that if the ID of the object you are requesting matches one of the known objects, that object is returned without a new trip to the database. The `reload()` method is similarly stubbed.

A sample usage might look like this:

```
```ruby
test "My projects might be properly saved" do
  @bluebook = Project.make(:name => "Project Bluebook")
  @runway = Project.make(:name => "Project Runway")
  mock_active_records(@bluebook, @runway)
  @bluebook.stubs(:save => true)
  @runway.stubs(:save => false)
end
```
```

Note that you have to mark the records you are going to use with the `mock_active_records()` method as well as actually specify any other stub or mock on those objects. There are a couple of things to watch out here, the most glaring of which is that all ActiveRecord you might find

4. This method is described in more detail at http://www.pathf.com/blogs/2009/08/using-mocha-for-activerecord-partial-mock...