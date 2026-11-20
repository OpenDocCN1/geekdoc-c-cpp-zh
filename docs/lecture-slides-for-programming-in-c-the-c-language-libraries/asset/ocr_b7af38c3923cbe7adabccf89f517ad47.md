+   - run gcov program to format data for display

+   - gcov generates sourcefile.gcov (or transformed version of this name) for sourcefile.cpp

+   - optimization and inline functions can cause strange behaviors in coverage statistics

+   - for example, optimization can cause multiple lines of code to be merged together, which will lead to unusual results for affected lines