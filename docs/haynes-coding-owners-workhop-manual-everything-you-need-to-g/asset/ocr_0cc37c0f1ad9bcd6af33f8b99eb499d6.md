# APPENDICES
# Challenge answers

+   ## SECTION 02
+   1. They must start with a letter and not use existing function or keyword names
+   2. 'b = int(a)'
+   3. A number with decimal points, e.g. 1.234
+   4. 'a += 5'
+   5. 25; it multiplies 5 by 3, and then adds the result on to 10. To get the other result of 45, use '(10 + 5) * 3' so that the addition is done first

+   ## SECTION 03
+   1. 'if a == 2' – the double equals signs mean comparison. A single sign means assignment
+   2. Spaces are preferred by most Python coders (e.g. four spaces for each level of indentation), but it doesn't matter. The main thing is to be consistent!
+   3. If 'a' is less than or equal to 5
+   4. '.lower()'
+   5. 'break'

+   ## SECTION 04
+   1. At the beginning, so that Python knows they exist before your main code tries to call them
+   2. They contain parameters – data passed to the functions. This data is then accessible as variables inside the function
+   3. 'def test(a = 10)'
+   4. 'return'
+   5. Local variables are only accessible inside the function in which they were created; global variables can be accessed in other functions and in the main code

+   ## SECTION 05
+   1. 'mystring[4]' – remember that we count from zero when going through elements!
+   2. Tuples are defined with round brackets and their contents can't be changed; lists are defined with square brackets and their contents can be changed
+   3. 'mylist.sort(key=str.lower)'
+   4. 'del employees["Bob"]'
+   5. 'def summary(*data):'

+   ## SECTION 06
+   1. '\n'
+   2. 'wb'
+   3. 'seek(offset)'
+   4. 0 to 65535, inclusive
+   5. Import the 'sys' module and it will be in 'sys.argv[1]'

+   ## SECTION 07
+   1. Import the 'sys' module and check 'sys.platform' – it's 'win32' for Windows, 'linux' for Linux, and 'darwin' for macOS
+   2. Import the 'os' module and do 'os.system("test.exe")'
+   3. Import the 'random' module and use 'random.randint(20, 90)'
+   4. Execute 'display.flip()'
+   5. Place the variables and function definitions in a separate file, e.g. 'mymodule.py', and then use 'import mymodule' in your main code file

+   ## SECTION 08
+   1. A method
+   2. In good coding practice, all class names start with capital letters
+   3. It is always called whenever a new instance of a class is created
+   4. A method that is automatically called whenever a certain attribute is set/changed
+   5. A variable shared between all instances of the class