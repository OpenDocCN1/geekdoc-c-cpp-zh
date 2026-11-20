# # Renaming Files

+   - To move the file/directory $source to $destination, use a command of the form:
+     `git mv [options] $source $destination`

+   - To move multiple files $s_1, $s_2, ..., $s_n to the directory $destination_directory, use a command of the form:
+     `git mv [options] $s_1 $s_2 ... $s_n \
+     $destination_directory`

+   - Some commonly-used options include:
+   
+   | Option | Description |
+   |--------|-------------|
+   | -f | force moving even if the target exists |

+   - To rename the file README to README.old, type:
+     `git mv README README.old`

+   - To move the files hello.cpp and goodbye.cpp to the directory src, type:
+     `git mv hello.cpp goodbye.cpp src`