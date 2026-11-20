+   - when using multiple inheritance, may want to ensure that only one instance of base-class object can appear in derived-class object
+   - **virtual base class**: base class that is only ever included once in derived class, even if derived from multiple times
+   - **virtual inheritance**: when derived class inherits from base class that is virtual
+   - virtual inheritance can be used to avoid situations like dreaded diamond pattern
+   - order of construction: virtual base classes constructed first in depth-first left-to-right traversal of graph of base classes, where left-to-right refers to order of appearance of base class names