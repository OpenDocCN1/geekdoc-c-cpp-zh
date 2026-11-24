+   * **hash(object)**
+   This function creates a hash value for the given object. Hash values are used to compare dictionary keys.
+   Parameter: object An object of any type
+   Returns: The integer hash value

+   * **input()**
+   * **input(prompt)**
+   This function obtains a sequence of characters from the user via the keyboard (standard input). If an argument is supplied, the prompt string is displayed to the console window (standard output) before characters are input.
+   Parameter: prompt A string displayed as the prompt to the user
+   Returns: A string containing the characters entered by the user

+   * **int(x)**
+   This function converts a number or string to an integer.
+   Parameter: x A string or numerical value
+   Returns: The new integer object

+   * **isinstance(object, name)**
+   * **isinstance(object, nametuple)**
+   This function determines whether an object is an instance of a class or subclass. The second argument can be a single class name or a tuple of class names. If a tuple is supplied, the function determines whether the object is an instance of any of the classes specified in the tuple.
+   Parameters: object An object of any type
+   name A single class name
+   nametuple A tuple of class names
+   Returns: True if the object is an instance of any of the classes provided as arguments, False otherwise

+   * **issubclass(class, name)**
+   * **issubclass(class, nametuple)**
+   This function determines whether a class is a subclass of another class. The second argument can be a single class name or a tuple of class names. If a tuple is supplied, the function determines whether the class is an instance of any of the classes specified in the tuple.

+   * **len(container)**
+   This function returns the number of elements in a container.
+   Parameter: container A container
+   Returns: An integer indicating the number of elements

+   * **list()**
+   * **list(container)**
+   This function creates a new list. If no argument is supplied, it creates an empty list. If container is a list, then a duplicate copy of that list is created; if it is a dictionary, a list containing the keys of the dictionary is created. Otherwise, if the container is a sequence, the new list contains the sequence elements.
+   Parameter: container A container whose elements are used to create the new list
+   Returns: The new list