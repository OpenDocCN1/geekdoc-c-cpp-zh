call Factory.attributes_for(:project) does not create an ActiveRecord object; it just returns a hash of the attributes defined by the factory. This is useful for use simulating an HTTP POST call in a controller test. You can also try Factory.stub(:project), which returns an object where the attributes are created as stubs. If you use the stub version, then any call that attempts to access the database via that object, for example, a call to save(), will result in an error.

Under normal circumstances, factory_girl considers create() to be the default and provides the shortcut Factory(:project). You can change the default strategy on a class-by-class basis, but I don’t recommend it; the readability confusion isn’t worth the slightly briefer syntax.

When you call a factory, you can override any of the default values by passing a hash to the factory_girl creation method, like so:

```
setup do
  @project = Factory.create(:project, :name => "Soups OnLine")
  @other_project = Factory.create(:project, :name => "Google Thumbnail")
end
```

# 6.8 Sequencing for Unique Attributes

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
  url { "#(name.downcase.gsub!( " ", "_"))" }
end
```