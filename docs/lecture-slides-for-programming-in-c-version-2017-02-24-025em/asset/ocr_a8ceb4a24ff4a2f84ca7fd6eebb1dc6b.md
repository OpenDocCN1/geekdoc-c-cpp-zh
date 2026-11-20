+   - name lookup in templates takes place in two phases:
+     - at template definition time
+     - at template instantiation time
+   - at template definition time, compiler parses template and looks up any *nondependent* names
+   - result of nondependent name lookup must be *identical* in all instantiations of template (since, by definition, nondependent name does not depend on template parameter)
+   - at template instantiation time, compiler looks up any *dependent* names
+   - results of dependent name lookup can differ from one template instantiation to another (since, by definition, dependent name depends on template parameters)
+   - two-phase name lookup can interact with inheritance in ways that can sometimes lead to unexpected problems in code
+   - may need to add “this->” or employ *using* statement to make name dependent (when it would otherwise be nondependent)