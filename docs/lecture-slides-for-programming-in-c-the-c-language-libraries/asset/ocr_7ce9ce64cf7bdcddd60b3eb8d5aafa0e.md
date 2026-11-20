+   - can include contents of another file in source using preprocessor #include directive

+   - syntax:
+     #include <path_specifier>
+     or
+     #include "path_specifier"

+   - path_specifier is pathname (which may include directory) identifying file whose content is to be substituted in place of include directive

+   - typically, angle brackets used for system header files and double quotes used otherwise

+   - example:
+     #include <iostream>
+     #include <boost/tokenizer.hpp>
+     #include "my_header_file.hpp"
+     #include "some_directory/my_header_file.hpp"