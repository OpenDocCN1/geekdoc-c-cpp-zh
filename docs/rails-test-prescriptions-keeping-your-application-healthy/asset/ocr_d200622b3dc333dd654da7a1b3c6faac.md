The identifier that introduces each record is then used to access the individual fixture entry within your tests. Assuming that this is the User class, you’d be able to retrieve these entries throughout your test suite as `users(:fred)` and `users(:barney)`, respectively. Unless you like trying to figure out what’s special about `users(:user_10)`, I recommend meaningful entry names, especially for entries that expose special cases: `users(:user_with_no_first_name)`.

An older mechanism for allowing access to fixtures as instance variables (in this case, `@fred` and `@barney`) can be turned on by setting `self.use_instantiated_fixtures = true` in the `test/test_helper.rb` file. This style is largely deprecated: it’s rather slow, and when all fixtures are loaded, it requires all your fixture entries to have different names across all classes. The feature is still there, however, and you might occasionally see it used in (really) old legacy code.

Unlike the normal way of creating ActiveRecord models, the YAML data is converted to a database record directly, without going through the normal ActiveRecord creation methods. (To be clear, when you use the data in your tests, those are ActiveRecord models—only the original creation of the data to the database bypasses ActiveRecord.) This means you can’t use arbitrary methods of the model as attributes in the fixture the way you can in a `create()` call. Fixture attributes have to be either actual database columns or ActiveRecord associations explicitly defined in the model. Removing a database column from your model and forgetting to take it out of the fixtures is a good way to have every single one of your tests error out. The fixture loading mechanism also bypasses any validations you have created on your ActiveRecord, meaning that there is no way to guarantee the validity of fixture data on load, short of explicitly testing each fixture yourself.

You do not need to specify the `id` for a fixture (although you can if you want). If you do not specify an `id` explicitly, the `id` is generated for you based on the YAML identifier name of the entry. If you allow Rails to generate these `ids`, then you get a side benefit: an easier way of specifying relationships between fixture objects. If your models have a relationship with models in another fixture file, the other object can be referenced using the name of the relationship and the identifier of the YAML entry in the other file. In other words, if we have a `company.yml` with this:

```
```yaml
slate:
  name: SlateCo
```
```