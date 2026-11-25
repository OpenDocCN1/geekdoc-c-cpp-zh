
call Factory.attributes_for(:project) does not create an ActiveRecord object; it just returns a hash of the attributes defined by the factory. This is useful for use simulating an HTTP POST call in a controller test. You can also try Factory.stub(:project), which returns an object where the attributes are created as stubs. If you use the stub version, then any call that attempts to access the database via that object, for example, a call to save(), will result in an error.

Under normal circumstances, factory_girl considers create() to be the default and provides the shortcut Factory(:project). You can change the default strategy on a class-by-class basis, but I don’t recommend it; the readability confusion isn’t worth the slightly briefer syntax.

When you call a factory, you can override any of the default values by passing a hash to the factory_girl creation method, like so:

```
setup do
  @project = Factory.create(:project, :name => "Soups Online")
  @other_project = Factory.create(:project, :name => "Google Thumbnail")
end
```

## 6.8 Sequencing for Unique Attributes

Often you need to have a value in your factory that is unique, even if you specify several objects. Email addresses are a common example, since many applications will require an email address to be unique in order to validate them. While you could explicitly specify an email address every time you call your User factory, that’s an error-prone pain in the neck. You can avoid this problem in factory_girl with sequences.

Declaring a sequence is simple. A sequence is defined inside the main FactoryGirl block and takes one argument that is incremented each time the sequence is invoked.

```
FactoryGirl.define do
  sequence :name do |n|
    "Project_#{n}"
  end
end
```

The sequence can be referred to explicitly:

```
factory :project do
  name { Factory.next(:name) }
  url { "#{name.downcase.gsub(" ", "_")}" }
end
```

But if the attribute has the same name as the sequence, factory_girl provides an implicit shortcut:

```
factory :project do
  name
  url { "#{name.downcase.gsub(" ", "_")}" }
end
```

If the sequence is used in only one place, you can declare it inside the factory definition where it is used.

```
factory :project do
  sequence(:name) { |n| "Project_#{n}" }
  url { "#{name.downcase.gsub(" ", "_")}" }
end
```

## 6.9 Freedom of Association

It’s easy to specify related objects in your factories. In this example, the factory for the Project class calls the User factory to create the associated object by explicitly noting that the user is an association. (In a one-to-many relationship, you probably want to do this from the belongs_to() side. In a many-to-many relationship, it doesn’t matter what side creates the items.) However, you do need to make sure that only one side of the relationship creates items; otherwise, you can get a circular dependency and a stack-too-deep exception. This example also uses the Faker gem (http://faker.rubyforge.org/) to generate random structured data.

```
factory :user do
  first_name { Faker::Name.first_name }
  last_name { Faker::Name.last_name }
end
```

```
factory :project do
  name "Dog Meet Dog Dot Com"
  association :user, :factory => :user
end
```

You can specify values for the subordinate object by adding them to the end of the association() call just like any other factory_girl factory invocation. In this snippet, every user created from a project association will have the first name Noel.

```
factory :project do
  name "Dog Meet Dog Dot Com"
  association :user, :factory => :user, :first_name => "Noel"
end
```

If the factory name and the association name match, the factory can be left off:

```
factory :project do
  name "Dog Meet Dog Dot Com"
  association :user
end
```

If you are following Rails conventions and the model name matches the attribute name in the expected way, the factory can be simplified even further:

```
factory :project do
  name "Dog Meet Dog Dot Com"
  user
end
```

In either case, creating a Project object via factory_girl implicitly creates, verifies, and saves a User object. As with regular attributes, the value of the associated object is available for later attribute blocks:

```
factory :project do
  name "Dog Meet Dog Dot Com"
  user
  label { "#{user.first_name}'s project" }
end
```

You can pass in your own associated object just as with any other attribute defined in the factory. This is how you can create multiple sibling objects:

```
setup do
  me = Factory(:user, :first_name => "Noel",
    :last_name => "Rappin")
  my_project = Factory(:project, :user => me)
  my_other_project = Factory(:project,
    name => "Soups Online", :user => me)
end
```

If you don't want the related object to be created, you need to explicitly set the object to nil when calling make():

```
Factory(:project, :user => nil)
```

You'll often find yourself wanting to create multiple factories from the same class. Users representing different roles or different classes of products...that kind of thing. You can specify a class name that is different from the factory name rather easily using the class option.

```
factory :cool_project, :class => Project do
end
```

You can also have one factory inherit from another factory, which keeps you from having to specify common default values in each factory.

```
factory :project do
  name "Dog Meet Dog Dot Com"
  user
  label { "#{user.first_name}'s project" }
end

factory :cool_project, :parent => :project do
  label { "A really nifty project" }
end
```

In this snippet, the cool_project factory also has a default user and a default name of "Dog Meet Dog Dot Com." Personally, I don't find the duplication of attributes to be onerous enough to justify the loss of readability—imagine that the project and cool_project factories are 300 lines apart in the factory file and trying to trace where the name value comes from.

Finally, factory_girl allows you to specify an arbitrary action after the factory is called by defining a callback method, either after_build(), after_create(), or after_stub(). These methods take a block and are called after the factory is invoked with the given build strategy, although calling a factory with create() will invoke both the after_build() and after_create() callbacks. The callback blocks take an optional argument, which is the fully created factory object.

## 6.10 Factories of the World Unite: Preventing Factory Abuse

The temptation when converting a project from fixtures to factories is to replicate your entire fixture setup from factory objects. You will get some benefits: the factory object will probably be easier to read and maintain than the fixtures were, and all your existing tests will pass.

However, the factory tests will probably be significantly slower than transactional factories, and you still have the problem of global, far away data definitions—though at least with factories, new tests can avoid using the global data.

The way to use factories is to create less data for each test. Create only the smallest amount of data needed to expose the issue in each test. This practice speeds up the test, makes the issue easy to see rather than burying it among dozens of fixtures, and makes the correctness of the test itself easier to verify.

## Factories and RESTful Authentication

The RESTful Authentication gem, which is commonly used for managing user logins, has a couple of mild testing gotchas when using factories.

First, the UserTest class generated by RESTful Authentication contains a private method called create_user(). If you are using FixtureReplacement, that's a name clash with the user-generation method automatically created from your User class blueprint. In this case, you can change the name of the method in the UserTest class, adjust the tests that call it, and move on from there.

More generally, RESTful Authentication provides test user accounts as fixtures. If you are truly going to avoid fixtures and you are using an older version of RESTful Authentication, then you may run into a problem with the login_as() method provided by RESTful Authentication and used throughout tests to set up a logged-in user. The login_as() method expects to take a symbol and look up the user data using the fixture-based users(:symbol) method. Even if you convert the RESTful Authentication fixture data to a factory-based setup method (useful if only because the RESTful Authentication accounts have known, encrypted passwords), you still need to change the login_as() method in lib/authenticated_test_helper.rb to take an actual User object rather than a symbol:

```
def login_as(user)
  @request.session[:user_id] = user ? user.id : nil
end
```

You can then use this with your factories with code like this:

```
setup do
  login_as(User.make(:role => "admin"))
end
```
