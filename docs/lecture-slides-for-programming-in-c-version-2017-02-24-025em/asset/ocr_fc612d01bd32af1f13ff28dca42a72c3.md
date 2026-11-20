+   - reference is name that refers to object (i.e., referee)
+   - in principle, **const** qualifier can be applied to reference itself (i.e., top-level qualifier) or referee
+   - since reference cannot be rebound, reference itself is effectively always constant
+   - for this reason, does not make sense to explicitly apply **const** as top-level qualifier for reference type and language disallows this
+   - **const** qualifier can only be applied to referee