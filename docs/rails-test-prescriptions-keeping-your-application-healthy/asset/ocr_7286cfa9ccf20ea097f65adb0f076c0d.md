In the previous factory, all the values are static and determined when
the factory file is loaded. If you want a dynamic value to be determined
when an individual factory object is created, just pass a block instead
of a value; the block will be evaluated when each new factory is called.

```
```ruby
FactoryGirl.define do
  factory :project do
    name "Dog Meet Dog Dot Com"
    start_date { Date.today - rand(50) }
  end
end
```
```

You can also refer to a previously assigned value later in the factory,
which is where these factories start to get powerful:

```
```ruby
FactoryGirl.define do
  factory :project do
    name "Dog Meet Dog Dot Com"
    url { " #{name.downcase.gsub( " ", "_")}" }
  end
end
```
```

What's nice about this is that the factory will still use the value in
the name attribute to calculate the URL, even if you pass the name in
yourself:

```
```ruby
test "factory girl url" do
  soup = Factory.create(:project, :name => "Soups Online")
  assert_equal("soups_online", soup.url)
end
```
```

Inside the factory, you can call any attribute in the model that has a
setter method; in other words, any virtual attribute in the model (like
the password attribute of a Devise User model) is fair game.

You can use this factory in several different ways. The most common is
to use the factory.create() method.

```
```ruby
setup do
  @project = Factory.create(:project)
end
```
```

This call to create() creates a Project instance using the default values
defined in the factories file and saves it to the database. Validations on
your ActiveRecord model will be called. (To be specific, factory_girl will
call save() on the object before it is returned.)

factory_girl provides three other build strategies that you can use if you
don't want to actually save a new record to the database. If you want a
real ActiveRecord instance, just not saved, call Factory.build(:project). The